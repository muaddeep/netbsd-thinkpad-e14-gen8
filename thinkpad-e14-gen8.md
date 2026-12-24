# NetBSD 11.1 on the ThinkPad E14 Gen 8

State on 24 December 2026.

- [Hardware](#hardware)
- [What works](#what-works)
- [Where the code is](#where-the-code-is)
- [What we changed, and why](#what-we-changed-and-why)
- [Building and installing](#building-and-installing)
- [Tests](#tests)
- [Known problems](#known-problems)

## Hardware

Lenovo ThinkPad E14 Gen 8, machine type 21Y2, BIOS R37ET26W (1.09), Secure Boot off.

| Part | Details | NetBSD driver |
|---|---|---|
| Processor | AMD Ryzen AI 5 330, 8 threads | |
| Memory | about 14 GB usable, the rest is reserved for graphics | |
| Graphics | Radeon 820M, PCI `1002:1902`: GC 11.5.3, DCN 3.6, SDMA 6.1.3, VCN 4.0.5 | `amdgpu` (port) |
| Screen | 1920x1200 | `amdgpufb` |
| Wi-Fi | Realtek RTL8922AE, Wi-Fi 7 | `rtwbe` (new) |
| Ethernet | Realtek 8168/8111 | `re` |
| SSD 1 | Samsung MZAL8512HFLU 512 GB (openSUSE and Windows) | `nvme` |
| SSD 2 | Kingston KC3000 2 TB (NetBSD) | `nvme`, [patched](kingston-kc3000.md) |
| Touchpad | Goodix `27c6:0f91`, I2C HID, interrupt through GPIO pin 8 | `imt`, `amdgpio`, patched |
| Keyboard and TrackPoint | PS/2, IRQ 1 and 12 | `pckbc`, patched |
| Sound | Conexant `1f87` (speakers, headphones), and HDMI | `hdaudio` |

## What works

| | Status |
|---|---|
| Kingston SSD | works, after a fix |
| Keyboard, TrackPoint | works, after a fix |
| Touchpad | works, after fixes |
| Text console at 1920x1200 | works |
| X with 3D (OpenGL 4.6) | works, with Mesa 26. Firefox uses it too |
| Brightness, with keys | works |
| Wi-Fi | works up to 802.11n, WPA2, 2.4 and 5 GHz |
| Ethernet | works without changes |
| Sound | works, after choosing the right output |
| Video decoding on the GPU | works for H.264, H.265, VP9 and AV1, in Firefox too after [one setting](#9-video-decoding) |
| Suspend | doesn't work: the laptop has only "modern standby", which NetBSD doesn't support |
| Wi-Fi faster than 802.11n | not supported by the driver |
| External monitors, built-in microphone | not tested |
| Bluetooth, camera, fingerprint reader, USB4 | not looked at. The kernel has no driver for the USB4 controllers |

## Where the code is

**[netbsd_src, branch `rtwbe`](https://github.com/muaddeep/netbsd_src/tree/rtwbe)** is the `netbsd-11` branch with these on top, oldest first:

1. The [`imt`](https://github.com/muaddeep/imt-driver) touchpad driver, and 802.11n for `net80211` and `iwm`. These were written earlier for another laptop. The Wi-Fi driver here uses the `net80211` part.
2. SSD, keyboard and touchpad interrupt fixes. The branch [`lenovo-e14`](https://github.com/muaddeep/netbsd_src/tree/lenovo-e14) ends here.
3. The Wi-Fi driver.

**[NetBSD-9070XT-GPU-driver-port, branch `lenovo-e14-gen8`](https://github.com/muaddeep/NetBSD-9070XT-GPU-driver-port/tree/lenovo-e14-gen8)** has:

- `sys/dev/pci/drm`: the Radeon driver
- `netbsd/patches`: three patches for the NetBSD source
- `netbsd/LENGPU`: the kernel config for this laptop
- `userland`: scripts for Mesa and X, and test programs

The Radeon fixes that aren't specific to this laptop are also in a [pull request to the original project](https://github.com/peryua/NetBSD-9070XT-GPU-driver-port/pull/1).

## What we changed, and why

### SSD

The Kingston hung during boot. See [kingston-kc3000.md](kingston-kc3000.md).

### Keyboard and TrackPoint

**Problem:** no interrupts at all, so the built-in keyboard was dead after the kernel started. The firmware says that IRQ 1 and 12 are active-low. NetBSD read that, ignored it, and used active-high.

**Fix:** use the polarity from the firmware for these two interrupts ([28d353d1](https://github.com/muaddeep/netbsd_src/commit/28d353d1adb5eb2e69759e7d3fe881ea121c162a)).

### Touchpad

Three separate problems:

- **No driver for its interrupt.** The touchpad interrupts through AMD's GPIO controller. NetBSD has a driver, `amdgpio`, but not in the standard kernel. The config `TPAD` adds it.
- **Bugs in `amdgpio`.** It turned a pin off for good after the first interrupt, and used the wrong polarity. Then each touch caused about 170 useless interrupts, because the driver didn't tell the controller when it was done ([00f94dd2](https://github.com/muaddeep/netbsd_src/commit/00f94dd229312a476d2b40a46dc6595598e582ec), [b97f3e2a](https://github.com/muaddeep/netbsd_src/commit/b97f3e2ad93670126f1d651ca0ee9ad648226579), [978c0b52](https://github.com/muaddeep/netbsd_src/commit/978c0b52fb3b7903a71e457901f3d38d9ef9c53d)).
- **It went dead one day, and stayed dead after reboots.** The touchpad has a switch for its surface, and remembers it while it has power. Something had turned it off, and NetBSD never turned it on. It also needs more time to wake up than the standard says. The patch `touchpad-switches.diff` fixes both. It is only in the graphics repository so far.

### Graphics

NetBSD 11's own Radeon driver is from Linux 5.6, years older than this GPU. We started from peryua's port of the OpenBSD 8.0 driver (Linux 6.18), made for a Radeon RX 9070 XT. The chip in this laptop is covered by that code, but nobody had run the port on it.

To make it start:

- **The video BIOS** is in an ACPI table (VFCT) on laptops. The port now reads it from there.
- **A NetBSD bug, and the hardest one to find.** Each processor core has a table (the PAT) that says how memory is cached. NetBSD set it only on the first core. On the others, "write-combining" memory was cached for reading. This GPU uses normal memory, so the driver read old data and waited for answers that had already arrived. The fix is one line: `cpu-pat.diff`. The bug isn't specific to this laptop.

Bugs that showed up in use:

| Problem | Cause |
|---|---|
| Damaged letters in X | zeros left in the CPU cache were written over newer data |
| The kernel hung | a list shared by several threads had no lock. OpenBSD runs this code under one big lock, and NetBSD doesn't |
| Programs stuck when closing the GPU | a wakeup got lost between two steps |
| The GPU stopped sending interrupts | a write that tells it to go on got lost. The driver now checks, and writes it again |
| No more GPU IDs after 65,535 opens | the search gave up at the first ID still in use |

**Brightness:** the driver now uses the panel's limits from the firmware. The brightness keys work through `brightness-keys.diff`. The level can be set in percent with `sysctl -w hw.amdgpu0.brightness=50`.

**X:** NetBSD's own Mesa is too old for this GPU. Mesa 26.3.2 goes into `/usr/pkg/mesa26`, and the system's own files in `/usr/X11R7` stay as they are. X uses the standard `modesetting` driver.

**Video decoding:** the kernel driver needed no changes. Mesa has to be built with its VA-API part, which `mesa-build-user.sh` now does. Firefox decodes video on the GPU only in a separate process, which is off by default on NetBSD.

Processor time for a 4K, 60 fps, H.265 clip:

| Program | Without the GPU | With the GPU |
|---|---|---|
| `ffmpeg`, decoding 6 s of video | 11.2 s | 0.3 s |
| `mpv`, playing 6 s of video | 15.9 s | 0.9 s |
| Firefox, 10 s of playing | 13 s | 0.6 s |

### Wi-Fi

NetBSD has no driver for the RTL8922AE. The new driver, `rtwbe`, uses Realtek's chip code from Linux (`rtw89`, under its BSD licence) and NetBSD's `net80211`.

- It has 802.11n with two antennas, channels up to 40 MHz, and encryption done by the card.
- If the card's firmware stops, the driver restarts it.
- Measured near the access point: 137 Mbit/s down and 88 Mbit/s up on 5 GHz, 11 and 14 Mbit/s on 2.4 GHz.

### Sound

No driver changes. NetBSD chose HDMI as the default output. This selects the speakers and headphones:

```sh
audiocfg default 1
mixerctl -d /dev/mixer1 outputs.master      # shows the volume
```

### Settings

| Setting | Why |
|---|---|
| `rtclocaltime=YES` in `/etc/rc.conf` | Windows keeps the hardware clock in local time |
| `hw.amdgpu0.brightness?=50` in `/etc/sysctl.conf` | brightness after boot |
| Fn+Esc | a laptop feature: switches F1 to F12 between special and normal keys |

## Building and installing

These are the steps we used, on the laptop itself, running NetBSD 11.1. We haven't repeated them from the start on a clean system, so expect to adapt them. `~/src` is the NetBSD source and `~/gpu` the graphics repository.

### 1. Get the source

```sh
git clone --depth 1 -b rtwbe https://github.com/muaddeep/netbsd_src ~/src
git clone -b lenovo-e14-gen8 https://github.com/muaddeep/NetBSD-9070XT-GPU-driver-port ~/gpu
```

### 2. Set the root disk

> [!IMPORTANT]
> The configs `KC3000`, `KBD` and `TPAD` contain the ID of **our** root partition. With it, your kernel won't find its root disk.

In `~/src/sys/arch/amd64/conf/KBD`, replace the ID in the `root on "wedge:..."` line with yours, or delete the last two lines (`no config` and `config`) to let the kernel choose. `LENGPU` includes `TPAD`, which includes `KBD`.

### 3. Add the graphics driver

```sh
cp -R ~/gpu/sys/dev/pci/drm ~/src/sys/dev/pci/drm
cp ~/gpu/netbsd/LENGPU ~/src/sys/arch/amd64/conf/
cd ~/src
for p in ~/gpu/netbsd/patches/*.diff; do patch -p1 < $p; done
```

Then change three files:

| File | Change |
|---|---|
| `sys/dev/pci/files.pci` | add at the end: `include "dev/pci/drm/files.drm"` |
| `sys/external/bsd/drm2/pci/files.drmkms_pci` | comment out the line that includes `files.amdgpu` |
| `sys/conf/majors` | the `drm` line should end with <code>drmbase &#124; drmkms &#124; dri</code> |

### 4. Build the kernel

```sh
cd ~/src/sys/arch/amd64/conf && config LENGPU
cd ../compile/LENGPU
make -m ~/src/share/mk MKCTF=no -j8 depend
make -m ~/src/share/mk MKCTF=no -j8
```

`MKCTF=no` is needed. After a change to `options` in the config, delete the `.o` files first.

For a kernel without the Radeon driver, skip step 3 and build `TPAD` the same way. That makes a good fallback, but it lacks `touchpad-switches.diff`.

### 5. Install the firmware

Both come from [linux-firmware](https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git). These are the files we installed, and maybe not all of them are needed.

- **Graphics**, from `amdgpu/` to `/libdata/firmware/amdgpu/`:
  `dcn_3_6_dmcub`, `gc_11_5_3_imu`, `gc_11_5_3_me`, `gc_11_5_3_mec`, `gc_11_5_3_mes1`, `gc_11_5_3_mes_2`, `gc_11_5_3_pfp`, `gc_11_5_3_rlc`, `psp_14_0_5_ta`, `psp_14_0_5_toc`, `sdma_6_1_3`, `vcn_4_0_5`, `vcn_4_0_6`, `vcn_4_0_6_1`, `vpe_6_1_0`, `vpe_6_1_1`, `vpe_6_1_3` (all `.bin`)
- **Wi-Fi**, from `rtw89/` to `/libdata/firmware/if_rtwbe/`: `rtw8922a_fw-4.bin`

### 6. Install the kernel

We start NetBSD from an EFI partition, with NetBSD's boot loader `bootx64.efi` (from `/usr/mdec`) in `/EFI/NetBSD/`. The menu is the file `/boot.cfg` on the same partition:

```
menu=NetBSD 11.1 with Radeon graphics:boot /EFI/NetBSD/netbsd.gpu
menu=NetBSD 11.1 without Radeon graphics (fallback):boot /EFI/NetBSD/netbsd.111
menu=NetBSD 11.1 without Radeon graphics, single user (repair):boot /EFI/NetBSD/netbsd.111 -s
menu=Boot prompt:prompt
default=1
timeout=5
```

The kernel can be anywhere the boot loader can read. **Always keep an entry with a kernel that works.**

### 7. Wi-Fi

Build the driver as a module:

```sh
mkdir -p ~/obj-rtwbe
cd ~/src/sys/modules/if_rtwbe
MAKEOBJDIR=$HOME/obj-rtwbe make -m ~/src/share/mk dependall
```

Then, as root:

1. Copy `if_rtwbe.kmod` to `/stand/amd64/11.1/modules/if_rtwbe/`.
2. Copy [files/rtwbe.rc](files/rtwbe.rc) to `/etc/rc.d/rtwbe` and make it executable. It loads the driver at boot, but stops doing so after two crashes in a row. `rm /var/db/rtwbe.*` turns it on again.
3. Put your network in `/etc/wpa_supplicant.conf`.
4. Add this to `/etc/rc.conf`:

```sh
rtwbe=YES
wpa_supplicant=YES
wpa_supplicant_flags="-B -s -i rtwbe0 -D bsd -c /etc/wpa_supplicant.conf"
dhcpcd=YES
```

To prefer the cable when both are connected, add `interface rtwbe0` and `metric 4000` to `/etc/dhcpcd.conf`.

### 8. Mesa and X

> [!WARNING]
> Don't run `userland/install.sh` from the graphics repository. It belongs to the original project, and replaces `/boot.cfg`, `xorg.conf` and the system's Mesa links.

Use `userland/mesa-build-user.sh`. It needs meson, ninja, llvm, bison, python, mako and libva from pkgin, `sudo` without a password, and the Mesa 26.3.2 and libdrm 2.4.134 source archives. The directories are written at the top of the script, so read it first.

Then:

- **To try it:** `/usr/pkg/mesa26/bin/startx3d` starts X with your `~/.xsession`.
- **For a login screen:** copy `netbsd/xorg.conf.amdgpu3d` to `/etc/X11/xorg.conf`, and change three files in `/etc/X11/xdm`:

| File | Change |
|---|---|
| `Xservers.ws` | `:0 local /usr/pkg/mesa26/bin/Xserver3d :0 -noretro vt05` |
| `xdm-config` | add `DisplayManager._0.terminateServer: true` |
| `Xsession` | add near the top: `export LD_LIBRARY_PATH=/usr/pkg/mesa26/compat:/usr/pkg/mesa26/lib` and `export LIBVA_DRIVERS_PATH=/usr/pkg/mesa26/lib/dri` |

Your user needs access to `/dev/dri/*`. Here that's the group `wheel`.

### 9. Video decoding

Programs find the video driver through `LIBVA_DRIVERS_PATH`, which `startx3d` and the `Xsession` change above set. Then:

- **Firefox** (tested with 140 ESR): set `media.rdd-process.enabled` to `true` in `about:config`, and restart it.
- **mpv:** `mpv --hwdec=vaapi film.mkv`
- **ffmpeg** (tested with `ffmpeg7`): `-hwaccel vaapi -hwaccel_device /dev/dri/renderD128`

Mesa prints `os_same_file_description couldn't determine if two DRM fds reference the same file description`. We saw no harm from it.

## Tests

| Test | Result |
|---|---|
| Wi-Fi, 9 hours overnight | 450 activities without a failure, all 3600 pings answered. The firmware stopped once, and the driver restarted it |
| Graphics, 5 hours of load and idle | no hang, 7,852 3D test runs all correct, 78 °C at most. Found the GPU ID bug |
| Graphics with all fixes, 30 minutes of load | no hang, no GPU errors, 1,746 3D test runs all correct |
| Opening the GPU 140,000 times | no failure |
| Video decoding, one clip per format | every frame the same as from the software decoder |
| Video decoding, 4 clips at once with 3D, 30 seconds | 238 clips decoded, all correct |
| Video in Firefox | the four formats play on the GPU with short test clips. YouTube plays, and its low processor use suggests the GPU too |

Long video playback hasn't been tested.

The test programs `glyphtest.c` (letters), `gputest.c` (3D) and `blendtest.c` (lost pixels, without X) are in `userland` in the graphics repository.

## Known problems

- **Very rarely, a letter lacks a few pixels:** 3 in 48 million in the last test. Drawing it again is correct. We don't know the cause. Turning off tile-based drawing (`AMD_DEBUG=nodpbb`), colour compression (`AMD_DEBUG=nodcc`), "dual quad" drawing, sample mask tracking or the SX blend optimizations for the X server didn't help. The last three have no option, so we patched Mesa for the test. With `nodpbb`, each of the 6 missing pixels was on the line where a letter's two triangles meet.
- **A second fault that loses small blocks of pixels** shows up in `blendtest`, when several copies run at once: 27 bad frames in eight 4-minute runs. With either `nodpbb` or `nodcc` there were none in four runs each. We haven't tested whether it affects normal use, and neither option is set.
- **X without 3D** (NetBSD's own X server and Mesa) crashes when it exits or resets. Start it with `-noreset`.
- **The touchpad fix** `touchpad-switches.diff` isn't in the `rtwbe` branch, only in the graphics repository.
- **No suspend**, so shut the laptop down instead of closing the lid.
