# NetBSD on a ThinkPad E14 Gen 8 (AMD)

How we got NetBSD 11.1 running on a Lenovo ThinkPad E14 Gen 8 (21Y2, Ryzen AI 5 330, Radeon 820M) with graphics, video decoding, Wi-Fi, touchpad and sound. NetBSD 11 has no working driver for several parts of this laptop.

| Document | About |
|---|---|
| [thinkpad-e14-gen8.md](thinkpad-e14-gen8.md) | The laptop: hardware, what works, every change and why, how to build and install |
| [kingston-kc3000.md](kingston-kc3000.md) | The Kingston KC3000 SSD that hangs after being idle, on Linux and NetBSD, and the fix. Not specific to this laptop model |

The code is in two other repositories:

| Repository | Branch | What's in it |
|---|---|---|
| [netbsd_src](https://github.com/muaddeep/netbsd_src) | [`rtwbe`](https://github.com/muaddeep/netbsd_src/tree/rtwbe) | NetBSD 11 with the SSD, keyboard and touchpad fixes and the Wi-Fi driver |
| [NetBSD-9070XT-GPU-driver-port](https://github.com/muaddeep/NetBSD-9070XT-GPU-driver-port) | [`lenovo-e14-gen8`](https://github.com/muaddeep/NetBSD-9070XT-GPU-driver-port/tree/lenovo-e14-gen8) | the Radeon driver, more kernel patches, Mesa and X scripts |

## Before you use any of this

- **It is AI-generated.** Claude (Anthropic's AI model) wrote these documents and nearly all of the code, working with the laptop's owner. The Radeon driver started from [peryua's port](https://github.com/peryua/NetBSD-9070XT-GPU-driver-port) of the OpenBSD driver, which its author also describes as AI-assisted. The Wi-Fi driver is based on Realtek's code in Linux.
- **NetBSD doesn't accept AI-generated code** without its core team's approval, so none of this has been submitted there.
- **It was tested on one laptop**, over two days in December 2026. Keep a kernel that works in your boot menu.
