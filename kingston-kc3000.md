# Kingston KC3000: the SSD hangs after being idle

**Short version:** in this laptop the drive stops answering after a few idle minutes when PCIe link sleep (ASPM L1) is on. Turning link sleep off for this one drive fixed it, at full PCIe 4.0 speed. It looked like a dying SSD, but the drive is healthy.

- [Symptoms](#symptoms)
- [The fix on Linux](#the-fix-on-linux)
- [The fix on NetBSD](#the-fix-on-netbsd)
- [Windows](#windows)
- [How we found it](#how-we-found-it)
- [An older report that looks the same](#an-older-report-that-looks-the-same)
- [What we don't know](#what-we-dont-know)

## The drive and the laptop

| | |
|---|---|
| Drive | Kingston KC3000 2 TB (`SKC3000D2048G`), PCI ID `2646:5013` |
| Drive firmware | EIFK31.6 |
| Laptop | Lenovo ThinkPad E14 Gen 8 (21Y2), Ryzen AI 5 330, BIOS R37ET26W (1.09) |
| Link | PCIe 4.0 x4 |

The Samsung SSD that came with the laptop works normally with link sleep on.

## Symptoms

**Linux** (openSUSE, kernel 7.3.9) logs these, and anything that touches the drive hangs for one or two minutes:

```
nvme nvme0: request 0x0 genctr mismatch (got 0x0 expected 0x6)
nvme nvme0: invalid id 0 completed on queue 0
```

After about 30 seconds the command times out and Linux resets the drive. It then works until it has been idle again.

**NetBSD** hangs at boot, repeating that it is waiting for the drive (`ld1` here). The first read never finishes, and NetBSD doesn't give up on it.

What the messages mean: each command has a number, and the drive should send that number back when it's done. Here it sent 0, so the system never got the answer it was waiting for. These are not read errors from bad flash.

## The fix on Linux

To try it, find the drive's address and turn link sleep off:

```sh
lspci -d 2646:5013
echo 0 | sudo tee /sys/bus/pci/devices/0000:c4:00.0/link/l1_aspm   # use your address
```

To make it permanent, for this model only, put this in `/etc/udev/rules.d/99-kingston-aspm.rules`:

```
ACTION=="add|bind", SUBSYSTEM=="pci", ATTR{vendor}=="0x2646", ATTR{device}=="0x5013", ATTR{link/l1_aspm}="0"
```

After a reboot, the `l1_aspm` file should contain 0.

The boot option `pcie_aspm=off` should also help, but we didn't test it, and it affects every device.

## The fix on NetBSD

A small patch to `sys/dev/pci/nvme_pci.c` turns link sleep off when the driver finds this drive, before its first command: [commit 7b5ab1a9](https://github.com/muaddeep/netbsd_src/commit/7b5ab1a9baccc972eaadde6d63978892df741778).

You need only the `nvme_pci.c` part. The commit also adds a kernel config, `KC3000`, which is tied to our own root partition.

With the patch, the kernel prints this at boot:

```
nvme1: KC3000: ASPM disabled (LCSR 0x10440042 -> 0x10440040)
```

An installer or a standard kernel doesn't have the patch, so it will probably hang. We built the first patched kernel on Linux, and started it from the other SSD.

## Windows

We didn't test this. The matching setting is Power Options → PCI Express → Link State Power Management → Off.

## What it costs

Probably some battery life, because the link stays awake. We didn't measure it. We saw no loss of speed.

## How we found it

One change at a time, on Linux:

| Link sleep | PCIe speed | Idle time | Result |
|---|---|---|---|
| on | 4.0 | a few minutes | hangs, 4 times in the first 12 minutes after boot |
| on | 3.0 | about 2 minutes | hangs, so the link speed isn't the cause |
| **off** | 3.0 | 5 minutes | 8 GB read at 3.1 GB/s |
| **off** | 4.0 | 5 minutes | 8 GB read at 5.6 GB/s |
| **off**, by the udev rule after a reboot | 4.0 | 5 minutes | 8 GB read at 5.6 GB/s, no errors in the log |

Then on NetBSD: the unpatched kernel hung at boot, and the patched one booted. After 5 idle minutes it read 4 GB at 3.8 GB/s. NetBSD has run from this drive since then, including a 9-hour and a 5-hour test of other parts of the laptop.

The drive itself is healthy: no media errors, 0% used, and its self-test passed.

To repeat the test, leave the drive alone for 5 minutes and then read from it. This only reads:

```sh
sleep 300; sudo dd if=/dev/nvmeXn1 of=/dev/null bs=1M count=8192 iflag=direct
sudo dmesg | grep nvme | tail
```

**Check the drive's name first.** `nvme0` and `nvme1` can swap places at each boot. For anything that writes, use the names in `/dev/disk/by-id/`.

## An older report that looks the same

[Linux bug 216536](https://bugzilla.kernel.org/show_bug.cgi?id=216536) (2022) describes a 4 TB KC3000 in another AMD Lenovo laptop, a Yoga Slim 7 Pro X, with the same messages. A replacement drive did the same, and Windows was unstable too. The same drive worked in another computer. Several workarounds in the NVMe driver didn't help, and the owner returned the drive. The bug is still open.

Nobody there tried turning link sleep off. The attached `lspci` output shows an interesting difference:

| | Laptop that failed | Computer that worked |
|---|---|---|
| Link speed | PCIe 4.0 | PCIe 3.0 |
| ASPM L1 | on | on |
| Deeper states, L1.1 and L1.2 | **on** | **off** |

Our laptop also had L1.1 and L1.2 on when it failed, and it failed at PCIe 3.0 too. So the deeper states may be the real problem, and turning off only those might be enough. **We haven't tested that.**

On Linux, the test would be to write 0 to `l1_1_aspm`, `l1_2_aspm`, `l1_1_pcipm` and `l1_2_pcipm` in the same `link` directory, leave `l1_aspm` on, and repeat the 5-minute test.

## What we don't know

- **Whose fault it is:** the drive's, the laptop's, or the combination.
- **Which state causes it:** L1 itself, or only L1.1 and L1.2.
- **Whether newer firmware helps:** Kingston's [EIFK31.7](https://media.kingston.com/support/downloads/SKC3000_SFYR_EIFK31.7_RN.pdf) fixes "excessive latency found on certain platforms". That may or may not be this. We didn't install it. The drive has only one firmware slot, so there's no older version to go back to.
- **Suspend and resume on Linux:** not tested. If the drive hangs after resuming, check that `l1_aspm` is still 0.

Don't update the firmware while the drive still hangs. Turn link sleep off first.
