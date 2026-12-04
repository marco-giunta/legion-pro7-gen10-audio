# Legion Pro 7/7i Gen 10 Linux Audio Driver
[![Build Patched Kernel RPMs](https://github.com/marco-giunta/legion-pro7-gen10-audio/actions/workflows/build_kernel.yml/badge.svg?event=workflow_dispatch)](https://github.com/marco-giunta/legion-pro7-gen10-audio/actions/workflows/build_kernel.yml)
![GitHub Downloads (all assets, all releases)](https://img.shields.io/github/downloads/marco-giunta/legion-pro7-gen10-audio/total?&logo=github&logoColor=white&label=Downloads&labelColor=%231a1a2e&color=%232196f3)

> Patched Linux audio drivers for Lenovo Legion Pro 7/7i Gen 10 (AMD & Intel). Includes Fedora RPM packages and installation automation.
>
> [mt7927 community patch](https://github.com/jetm/mediatek-mt7927-dkms) also included to enable Wi-Fi and Bluetooth on the AMD model (pre-7.2 releases), as well as [non-audio related, Legion-specific fixes](patches/extras) to fix some broken keyboard functionality and add keyboard backlight support.

## Project status (7.3+)

### Driver status

The AW88399 HDA side codec driver is now included in any 7.3+ kernel that has enabled `CONFIG_SND_HDA_SCODEC_AW88399_I2C=m`; the main audio work is done. There are some improvements and cleanups coming with 7.4 and others I will submit for 7.5+, but most of these won't make any difference in day-to-day operation; in that regards, the code is complete. The main difference is AFR10 support coming in 7.4 (see below); for everyone else, you no longer need to compile a custom kernel on Fedora or any other distro with an up-to-date kernel.

### Firmware status

> [!NOTE]
> The firmware binaries have been [merged in the `linux-firmware` repository on 2026/11/14](https://gitlab.com/kernel-firmware/linux-firmware/-/commit/1cafb17a3ead182e37ab572964bee2a692a554c5).
> However, the driver will only be able to make use of these files starting with kernel 7.4-rc1, and it may take some time for distributions to package them.
> Therefore, for now, ***even on kernels 7.3+, users need to [install firmware manually](https://github.com/nadimkobeissi/16iax10h-linux-sound-saga#step-1-install-the-aw88399-firmware).***

> [!IMPORTANT]
> Kernels 7.4 include breaking changes regarding how firmware is loaded. Even if you manually installed the firmware under 7.3, in order for audio to keep working under 7.4, you *must* follow [these instructions](https://github.com/nadimkobeissi/16iax10h-linux-sound-saga#step-1-install-the-aw88399-firmware), which have to be performed once (and realistically speaking, there will never be further such changes).
> With that said, by the time stable 7.4 reaches mainstream distributions, hopefully the required firmware will already be packaged by your distro, meaning no further manual action would be required.

> [!IMPORTANT]
> The AFR10 model's IDs (17aa3934/5) were reported after the original firmware submission. Therefore, AFR10 owners will still have to install firmware manually for now (see above).

### The future of the AW88399 HDA side-codec driver and of this repo

I will continue maintaining the upstream AW88399 HDA driver for the foreseeable future, providing code improvements, bugfixes, and most importantly support for any new device that may need it. I may also branch out to other Awinic platform, given the experience I've collected with them over time.

As such, I will leave this repo open in case users want to report new devices, bugs, or more generally have a targeted way of contacting me (though I also plan to be reachable via traditional channels like bugzilla or via email). In particular, I will keep updating as needed the documentation regarding e.g. supporting new devices, to ensure it accurately follows the current upstream driver state. Some things, like the main README, will remain mostly unchanged (either for historical reference, or because they describe timeless pieces of information, like the supported models list, the context behind the AW88399 HDA driver, how to use the easyeffects profiles, etc.).

Overall, updates on this repo will inevitably slow down, as the main audio work is done. In particular, I will no longer publish precompiled kernels after the 7.2.15 EOL, as Fedora is about to start shipping the official 7.3+ kernel release (which includes the AW88399 HDA driver enabled, see [here](https://bugzilla.redhat.com/show_bug.cgi?id=2537033), [here](https://gitlab.com/cki-project/kernel-ark/-/merge_requests/4756), and [here](https://gitlab.com/cki-project/kernel-ark/-/commit/3bc75d23b588ab82e472ec21b2d0a499d85cce28)).
With ~1000 total downloads by ~30 dedicated users (most of whom relied on the automated script), I'm more than happy with how this repo's Actions pipeline has served its purpose ([see here for some stats](https://tooomm.github.io/github-release-stats/?username=marco-giunta&repository=legion-pro7-gen10-audio)).

> [!NOTE]
> 7.4 and 7.5 will contain several bugfixes I sent after this repo was "closed" (nothing major, but still). I am also working on reworks and clean-ups to the Awinic codebase, hopefully to be shipped between 7.5 and 7.6. Therefore, the patches in this repo are kind of deprecated; please refer to the current upstream if needed.

### 7.3+ FAQ

#### I installed my distro's stock kernel 7.3+ package but audio is still broken.

Before opening an issue, please try following the steps from the [basic troubleshooting guide](https://github.com/nadimkobeissi/16iax10h-linux-sound-saga#audio-still-broken-even-on-kernel-73).

#### I own the AFR10 and still need a custom kernel to fix audio, what should I do?

These are your options:

- Download the AFR10 IDs backport patch you can find in the `fix/patches/` folder in [Nadim's repo](https://github.com/nadimkobeissi/16iax10h-linux-sound-saga), use it to patch 7.3.x kernels, and compile custom kernels until stable 7.4 starts shipping;
- Compile vanilla (i.e. unpatched) release candidate versions of 7.4 (any 7.4-rc1+ is fine);
- Install 7.4-rc1+ from your distro's testing branch.

To compile a custom kernel on Fedora, you can use my [self-compile](/docs/self_compile.md) and [manual install](/docs/manual_install.md) guides. Alternatively, start making your own GitHub RPM releases, either by forking this repo and using my Actions script to make your own releases, or more simply by copying the corresponding YAML in your own repo and adapting its contents regarding where to take which patch file from.

#### I need the smart connect/camera switch cover extra patches on 7.3+.

If you can't wait for the 7.4 release around December 2026, you can keep compiling custom 7.3 kernels (see previous entry) or use the `KEY_UNKNOWN` workaround documented in [patches/extras/](/patches/extras/).

#### What about the keyboard backlight controls extra patch?

Other people are developing a similar driver and partially reworking the Lenovo kernel codebase (see [here](https://lore.kernel.org/platform-driver-x86/763d672c-0d4b-81ac-2d51-72e29fde8a14@linux.intel.com/T/#mbb6f3f270dadfa228f07fcf362a678947b188266) and [here](https://lore.kernel.org/platform-driver-x86/20261121033322.974635-1-dcemin@nvidia.com/T/#t)). I provided some feedback on the kernel mailing lists regarding certain implementation details, but overall the `hid-lenovo-legion` driver's submission is no longer my responsibility, so to speak (which makes me happy, since I don't really have enough time for that). The Legion backlight driver should be in 7.5, and it will support some extra features, such as intermediate brightness levels (i.e. 9 steps via software slider instead of the 3 you get with Fn+Up/Down).

In the meantime, please use the latest patches from the KML threads (you can also compile a dkms module/custom kernel with my original implementation, which works fine but is deprecated).

----

## Pre-7.3 Readme

> [!NOTE]
> **The AW88399 HDA side codec driver has been [merged into the Linux kernel](https://github.com/torvalds/linux/commit/e5c91aac491def6ab3f90c4cc246e3fcb0f8f058) and [is now shipping starting with 7.3-rc1](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/diff/sound/hda/codecs/side-codecs/aw88399_hda.c?id=v7.3-rc1&id2=v7.2).** Once the 7.3 kernel reaches your distribution, you will only need the firmware file installed, no custom kernel required. Until then, this repository will continue to provide patched kernels for 7.1 and 7.2. See [the upstream tracking issue](https://github.com/nadimkobeissi/16iax10h-linux-sound-saga/issues/65) and the [upstream folder](/upstream/) for historical info about the upstream submission.

> [!IMPORTANT]
> **Firmware note:** The firmware file (`aw88399_acf.bin`) is not yet in the `linux-firmware` repository. *Even on kernel 7.3-rc1+, users currently need to install it manually.*
> The required firmware for all currently supported models has been submitted by AWINIC and Lenovo to the linux-firmware repo; see [here](/upstream-fw/) for more info.

Recent Lenovo Legion laptops drive their woofers using the AW88399 Smart Amp via I2C bus as side codecs to a Realtek ALC287 HDA codec, in a setup that requires a driver which currently doesn't exist in the mainline Linux kernel. Due to this, on the current stock Linux kernel, the woofers don't work, and as a result the speakers lack bass and overall sound quiet and tinny.

Other Legion models have simpler issues such as needing a mic boost calibration quirk or simply some software EQ rather than a kernel fix.

This repository provides kernel patches and pre-built RPM packages for the models that need a custom kernel, and documentation for those that don't.

### Supported Models

| OEM    | Model                         | CPU OEM | DMI  | Upstream support introduced in |
|--------|-------------------------------|---------|------|--------------------------------|
| Lenovo | Legion Pro 7i Gen 10 16IAX10H | Intel   | 83F5 | 7.3-rc1                        |
| Lenovo | Legion Pro 7 Gen 10 16AFR10H  | AMD     | 83RU | 7.3-rc1                        |
| Lenovo | Legion Y9000P IAX10           | Intel   | 83F5 | 7.3-rc1                        |
| Lenovo | Legion R9000P ADR10           | AMD     | 83LV | 7.3-rc1                        |
| Lenovo | Legion R9000P ADR10H          | AMD     | 83RV | 7.3-rc1                        |
| Lenovo | Legion R9000P AFR10           | AMD     | 83F6 | 7.4-rc1                        |

### Models potentially supported

| Model                       | Rationale |
|-----------------------------|-----------|
| Lenovo Legion R9000P AFR10H | shares audio driver with the AFR10, which in turn shares a BIOS update package with the supported Legion Pro 7 16AFR10H; its Windows audio driver includes the `AWDZ8399.bin` firmware |
| Lenovo Legion Y9000P IAX10H | shares a BIOS update package with the supported Legion Pro 7i 16IAX10H / Y9000P IAX10, and its Windows audio driver includes the awinic firmware |
| Lenovo Legion Pro 7 Gen 9 16ADR10H | shares the same Windows audio driver package as the supported Legion Pro 7 16AFR10H, including an identical `AWDZ8399.bin` firmware file |

If you own one of these models and your woofers are broken on Linux, you are likely a candidate for this driver. Please verify that your laptop passes the checks described [in this section](#will-this-patch-work-on-other-laptops), then open an issue using the ["support new laptops" guide](/docs/support_new_laptops.md) (see [#9](https://github.com/marco-giunta/legion-pro7-gen10-audio/issues/9) for an example).

It's possible that some of these laptops share codec/ACPI SSIDs with the already supported Legions, in which case the current patch would already work out of the box. Knowing about this would be useful to make the documentation more accurate.
In this case, *while running the patched kernel from this repo or kernel 7.3-rc1+ and the firmware correctly installed*, please open an issue stating that audio works and the output of these commands:
```sh
sudo dmesg | grep -Ei "aw88399|AWDZ8399|alc269"
cat /sys/class/dmi/id/product_family
cat /sys/class/dmi/id/product_name
```

### Other models with separate, simpler fixes

These models do *not* need a patched kernel, only some software tweaks; see the ["Other Legions" guide](docs/other_legions_guide.md).

| OEM    | Model                         | CPU OEM |
|--------|-------------------------------|---------|
| Lenovo | Legion Pro 5i Gen 10 16IAX10H | Intel   |
| Lenovo | Legion Pro 5 Gen 10 16AFR10   | AMD     |
| Lenovo | Legion Pro 5 Gen 9 16ADR10    | AMD     |
| Lenovo | Legion 5i/7i Gen 10 16IAX10   | Intel   |

> *Note on the 7i 16IAX10*: Almost all the models above have no smart amplifier hardware at all (verifiable on [Lenovo's PSREF](https://psref.lenovo.com)), so the patch doesn't apply because there is no dedicated hardware to drive at the kernel level. Furthermore, all these laptops only have 2 speakers, unlike the 4 separate tweeters/woofers pair as the supported Pro 7 models.
>
> The Legion 7i 16IAX10 is an exception: while it also has only 2 speakers, it does use a Cirrus CS35L56 smart amp, but its driver and firmware are already upstream. Therefore, though once again no patched kernel is needed, things like outdated firmware packages can break audio beyond what easyeffects can fix; see e.g. [here](https://forums.linuxmint.com/viewtopic.php?t=455596). So if audio is broken (and not simply quiet or lacking bass) you may need to diagnose further.

Other Legion models may also benefit from this patch despite being currently unsupported.
To determine whether your laptop is a candidate for this driver, see **Step 0** of the [manual installation guide](docs/manual_install.md) or the [**"Will this patch work on other laptops?"**](#will-this-patch-work-on-other-laptops) guide. In short, the laptop must have dedicated woofers driven by an AW88399 Smart Amplifier. The linked guide explains how to verify this using the speaker specifications, ACPI tables, and the official Lenovo Windows audio driver for your machine.

### Credits & Attributions

- *Audio patch*: This work builds upon the [original Intel audio fix](https://github.com/nadimkobeissi/16iax10h-linux-sound-saga) by **Lyapsus**, **Nadim Kobeissi**, and contributors. Their incredible work made this project possible.

- *mt7927 patch*: all credit goes to [jetm and contributors](https://github.com/jetm/mediatek-mt7927-dkms).

- *Smart Connect key fix, Camera Privacy switch fix, and keyboard backlight driver*: [these patches are all by me](patches/extras/). Credit for reverse engineering the USB HID protocol goes to the [LenovoLegionToolkit project](https://github.com/LenovoLegionToolkit-Team/LenovoLegionToolkit/tree/master).

More detailed credits are available [here](#credits).

### Repo features & disclaimers

**What's new in this fork:**
- **Automated Fedora RPM builds** via GitHub Actions
- **Installation wizards** and automation scripts
- **Comprehensive self-compile guide** for Fedora
- **[mt7927 community patch](https://github.com/jetm/mediatek-mt7927-dkms)** to enable Wi-Fi and Bluetooth on the AMD model (pre-7.2 releases)
- **easyeffects profiles** to restore some Windows-like features
- **[extra patches](patches/extras/)** to allow for correct remapping of the Smart Connect (F11) key, properly register the camera privacy switch's presence in userspace, as well as a new driver to allow for the keyboard backlight brightness to be controlled from the OS (i.e. without the Fn+Up/Down combos)

The actual AW88399 driver development is now shared between this fork and the original repo, as I now maintain both.

***AI usage disclaimer:*** 

**TL;DR:** a human wrote the kernel code (which passed review by senior audio maintainers and has been completely merged upstream); the scripts and tooling *exclusive to this repo* were developed with AI assistance on top of human design (bugfixes, brainstorming, boilerplate, aesthetic improvements). The research on which the documentation is based is AI-free; all documents have sources (official Fedora docs, other human-written GitHub repos, etc.).

**Longer version:** Especially in the earlier stages of this project, I relied on claude.ai for help with things I didn't fully understand; as I learned more about Linux and audio, I became more confident and less reliant on those tools. I can attest that ***all the code I added to the original patch was written by me, based on existing Linux code and documentation*** (see e.g. [here](https://github.com/nadimkobeissi/16iax10h-linux-sound-saga/issues/30#issuecomment-4176726805) and [here](https://github.com/nadimkobeissi/16iax10h-linux-sound-saga/issues/55)). Likewise, ***the guides and tools in this repo were written and tested by me, based on official Fedora documentation***.
I still use AI for brainstorming or assistance with bugs; for example, Claude helped me fix or improve some parts of the GitHub Actions pipeline and the install script. These changes were limited to bugfixes or minor improvements; the overall logic and design are my own. Most importantly, it had no role in writing the actual kernel patch code.
More generally, Claude was part of how I learned (alongside reading documentation and experimenting on my hardware), but the end result reflects my own understanding and work. Therefore, while everything distributed in this repository is human-written, I think it's only fair to acknowledge the role LLMs played in getting there.

***Responsibility disclaimer:*** Although I tested everything on my own hardware and at my own risk, and can attest everything works, this software is provided *as is*. Use it at your own risk; I take no responsibility for any damage or issues that may occur.

---

# Install guide
## Before You Begin
### Patched kernel RPMs compatibility
The install instructions below assume you're using Fedora and installing the patched kernel using the prebuilt RPMs from this repo. If you're on a different Linux distro or prefer to compile your own kernel RPMs, see the FAQ for manual patching instructions.

The automated install script supports stock Fedora. On Fedora derivatives (such as Nobara), the script will still install the patched kernel and the aw88399 firmware, but will skip the NVIDIA driver step, as derivatives typically manage their own driver stack. In that case, you may need to rebuild your NVIDIA drivers manually after rebooting into the patched kernel.

Alternatively, for Fedora derivatives, the manual install instructions should still work, but you may need to adapt the steps.

### Secure Boot 
The precompiled kernel distributed in this repo is unsigned, unlike the stock Fedora one. If Secure Boot is enabled, attempting to boot the patched kernel from GRUB will result in a black screen. 
The same applies to NVIDIA drivers: since they are not part of the kernel and are unsigned by default, they will also be blocked by Secure Boot and cause the same issue.

Because of this, Secure Boot must either be disabled or properly configured before the patched kernel or NVIDIA drivers can be used.

*Recommended approach*:
1. Disable Secure Boot in the BIOS;
2. Install the patched kernel and NVIDIA drivers, and verify that the system boots correctly;
3. Optionally, sign the kernel and drivers, then re-enable Secure Boot (see the [Secure Boot guide](docs/secure_boot.md) for instructions).

> [!WARNING]
> If you dual boot Windows, ***before changing any BIOS setting***, go to https://account.microsoft.com/devices/recoverykey and make sure you have your BitLocker recovery key saved and noted down. Windows will ask for it e.g. after disabling Secure Boot, so make sure you're not locked out.

## Installation guides
There are two main ways to install the patched kernel on Fedora.
### Automated Installation
The easiest method is to run the automated wizard:
```bash
curl -fsSL https://raw.githubusercontent.com/marco-giunta/legion-pro7-gen10-audio/legion_audio/scripts/install.sh | sudo sh
```

This script will guide you through installing the required firmware, the NVIDIA drivers from the RPM Fusion nonfree repo, and the patched kernel's RPMs.
If you wish to customize the install (for example, to install the proprietary NVIDIA driver from a different repo, or to use open source ones instead), please refer to the ["manual installation"](#manual-installation) section below.

> [!IMPORTANT]
> Beyond the audio fix (and the WiFi+BT mt7927 patch on pre-7.2 kernels), the prebuilt RPMs also include patches for other Legion-specific kernel behavior that are pending upstream inclusion or have yet to reach the stable kernel. See [the `patches/extras/` folder](patches/extras/) for details on what is included and why, including workarounds for remapping the Smart Connect key (F11), fixing the camera privacy switch under Linux, and properly enabling support for the keyboard brightness controls in the OS.

> [!TIP]
> As with any script you run with elevated privileges, you are encouraged to [read it](scripts/install.sh) before running it. The script is short, commented, and does only what is described above.
>
> You are also strongly encouraged to read the ["How do I know the prebuilt RPMs and install scripts are safe?" FAQ entry](#how-do-i-know-the-prebuilt-rpms-and-install-scripts-are-safe).

After the script is done, reboot; your system should automatically boot the patched kernel. You can confirm this by running `uname -r`; if you see a string containing the word `legion`, you're good to go. Otherwise, reboot your computer and repeatedly press the ESC key during boot to access the grub menu. You'll find an entry labeled `<...>.legion<...>.fc<...>.x86_64`; select it with the up/down keys, then press enter.

### Manual installation
If you'd rather not run an automated script, follow the steps [in this guide](docs/manual_install.md) to install everything manually; they are functionally equivalent to the install wizard.

## Optional Post-installation Steps

### Secure Boot
Once the patched kernel and NVIDIA drivers are working, you can optionally re-enable Secure Boot by signing the kernel and modules with your own Machine Owner Key (MOK). See the [Secure Boot guide](docs/secure_boot.md) for full step-by-step instructions.

### Set the patched kernel as persistent default
If you keep both the patched and stock kernels installed (recommended), and you update to a stock Fedora kernel newer than the currently installed Legion kernel, the stock one will silently reclaim the default GRUB boot entry. Because of this, the patched kernel will no longer automatically boot, and you'll have to select it manually from the GRUB boot menu on every startup. The fix below automatically re-asserts the patched kernel as default after every kernel install.

[All credit for this fix goes to GitHub user mikaeldui.](https://gist.github.com/mikaeldui/bf3cd9b6932ff3a2d49b924def778ebb)

1. Create the post-install script:
```bash
sudo mkdir -p /etc/kernel/postinst.d
sudo nano /etc/kernel/postinst.d/99-default
```

2. Paste the following inside the terminal:
```bash
#!/bin/sh

set -e

grubby --set-default=/boot/$(ls -v /boot | grep vmlinuz.*legion | tail -1)
```
Save the script with `CTRL+X`, followed by `y`, then `ENTER`.

3. Set the correct ownership and permissions:
```bash
sudo chown root:root /etc/kernel/postinst.d/99-default
sudo chmod u+rx /etc/kernel/postinst.d/99-default
```

These steps have to be performed only once. You can verify the default kernel at any time by running `sudo grubby --default-kernel`; the output should contain the word `legion`.

> [!NOTE]
> If you install the latest Legion kernel from this repo *before* the corresponding version ships in the official Fedora `kernel` repo, `dnf` will skip updating the stock kernel, and the above will be a non-issue. Since the releases in this repo are synced with upstream (and in particular, relying on `fedpkg` means that I don't have to wait for the official update to be out before I can build the latest kernel), this is perfectly viable.
> That said, it requires the user constantly monitor `dnf update` to sync between kernel versions, hence the above fix is still recommended.

### Echoing jack issue fix
While headphones are plugged in the jack port, if both music is playing and the mic is recording (e.g. you are on a discord call while playing a game), if the output volume is high enough, the mic will pick up a quieter copy of the signal being played, causing an annoying echo (quiet but audible). [Based on my findings](https://github.com/nadimkobeissi/16iax10h-linux-sound-saga/issues/34#issuecomment-4176480130), this is a hardware limitation that Windows fixes with clever proprietary software that cannot be easily replicated 1:1 under Linux. To fix this issue, you have two options:
- Use a jack to usb adapter, as the usb ports use different electronics and are unaffected by this issue;
- Install easyeffects and import my [echo canceling profile](easyeffects/echo_canceling.json), which is designed to approximate what I think Windows is doing. On one hand, this profile completely kills off the echo, but on the other, voice clarity and words intellegibility decrease compared to when there is no sound being played during the recording. In simple scenarios, the overall performance should be acceptable; however, please be aware that results may vary, especially if the easyeffects profile is being stacked on top of other software with independent signal processing (e.g. discord's default noise canceling/autogain settings). You're welcome to experiment with different easyeffects settings (if you find a better solution, please open an issue and let me know), but if the performance isn't up to par for your use case, it's probably easier to just rely on a usb adapter.

If you want to use easyeffects, I recommend using the flatpak version, as it already comes with all the necessary plugins and is guaranteed to be up to date (the Fedora package, instead, tends to lag behind). 
While easyeffects is running, you will see devices called "Easy Effects Sink" and "Easy Effects Source" pop up in your sound settings; do *not* select them, as easyeffects is designed to automatically hijack the default devices.

### Improved speakers loudness
If you want to make the speakers a bit louder, you can import my [loudness profile](easyeffects/loudness.json); this is useful to make perceived volume closer to Windows. 
This profile simply applies a slight boost, designed to make lower volume levels more usable. Feel free to increase the boost amount, but don't overdo it to avoid damaging the speakers.

### Screaming speakers issue
If you use live monitoring applications (like reaper or audacity) with the headphones unplugged, and have both the speakers and the internal mic active, as long as either volume is high enough, the speakers will start emitting an annoying high pitch sound due to a feedback loop of echoing signals. Just like the echoing jack issue, this is a hardware limitation that Windows solves using proprietary software. It's possible that this may be fixed using another easyeffects profile (e.g. a notch filter), but given that is quite a niche scenario, I'd recommend just using headphones if this is your use-case; this will remove the spurious signal and completely solve the issue.

---
# FAQ
### Can I use this on other Linux distros?
The prepackaged RPMs are Fedora-specific. For other distros, follow the steps in [Nadim's repo](https://github.com/nadimkobeissi/16iax10h-linux-sound-saga) to compile the Linux kernel without relying on Fedora specific tools.

The new config parameter introduced by this patch which you must add to your configuration file is:
```
CONFIG_SND_HDA_SCODEC_AW88399_I2C=m
```
This applies to both Intel and AMD models. For everything else, it's recommended you use your existing distro kernel config as a base by copying `/boot/config-$(uname -r)` and appending the line above, as described in Nadim's main guide (the one that relies on the kernel's `make` utilities directly). If your distro offers higher-level build tooling (similar to Fedora's `fedpkg`), you may be able to pass new kconfig parameters directly rather than editing the config file manually; check your distro's documentation. For more details on the differences between these build methods, see Nadim's repo.

> [!TIP]
> If on top of the AW88399 HDA driver you're adding anything from [/patches/extras/](/patches/extras/) (e.g. the keyboard backlight driver patch), also add the kconfigs from [this file](/patches/extras/extras-kconfig.txt).

### Can I build my own kernel RPMs on Fedora?
If you wish to compile your own kernel under Fedora Linux, I recommend using my [Fedora specific self-compile guide](docs/self_compile.md) over the [original](https://github.com/nadimkobeissi/16iax10h-linux-sound-saga), as it will make the process much easier: thanks to `fedpkg`, there is no need to manually pick kernel parameters, setup NVIDIA drivers, generate the initramfs, update the grub menu, or copy the files needed to install the patched kernel.

There exist multiple ways to compile the Linux kernel under Fedora (with some guides you can find online based on older methods); I recommend the approach detailed in my guide because it's the most up to date, high level, and beginner-friendly, as well as being based on the latest official method recommended by the Fedora docs themselves (see the guide for Fedora docs sources).

### Will this overwrite the stock kernel?
No. The original kernel remains installed unless you manually remove it, *which you never should*; it's recommended to always keep a backup. You can select which kernel to boot from the GRUB menu (quickly press ESC repeatedly during boot).

### How do I update to a newer kernel version?
Simply re-run the install script; it will automatically download and install the latest kernel built by GitHub Actions, while skipping the pre-install steps that have been already completed.

Alternatively, download and extract the updated tarball, then run the same `dnf install --nogpgcheck` command detailed in the ["manual installation"](docs/manual_install.md) guide; anything else (like installing the firmware, installing the NVIDIA driver akmod package, etc.) has to be done only once, no need to repeat those steps.

### How do I remove an older version of the patched kernel?
The recommended way to uninstall old kernel builds is to do nothing at all: by default, Fedora keeps around three kernels as fallback, so when you install a new one, the oldest will be removed.

To manually remove a kernel, you can use `dnf remove` on all the RPM packages that were installed by the wizard or you, which you can find using `rpm -qa | grep legion`. Another (slightly faster) way to remove all these packages is by using `dnf history undo` on the original transaction (check which number you need using `dnf history list`). 
Keep in mind that `dnf` prevents the user from removing the kernel currently in use for obvious reasons, so if you want to remove an older install, ensure you do this after booting another kernel from the grub boot menu.

### Do I need to reinstall after Fedora updates?
Regular Fedora updates won't affect the custom kernel. However, when new kernel versions are released, you may want to install updated versions from this repository for the latest features and security fixes.

### Where does the firmware come from?
See [this section of the manual install guide](/docs/manual_install.md#step-3-verify-the-windows-audio-driver-contains-the-aw88399-firmware-binary) for details on how `aw88399_acf.bin` was extracted from the Windows driver, and how you can extract it yourself if you wish to do so.

### How do I know the prebuilt RPMs and install scripts are safe?
The automated install script downloads and installs prebuilt kernel RPMs from this repository's [releases page](https://github.com/marco-giunta/legion-pro7-gen10-audio/releases). There are several layers of verifiability:
- The RPMs are built automatically by the [GitHub Actions workflow](.github/workflows/build_kernel.yml) from the patch files in this repository, with a public build log for every release (see [here](https://github.com/marco-giunta/legion-pro7-gen10-audio/actions)). These files were *not* uploaded manually by me, and the workflow that generated them is short and auditable. SHA-256 checksums are generated and verified during installation, so you can confirm the files were not corrupted or tampered with in transit.
- The install script itself is [readable here](scripts/install.sh). It downloads the RPMs, verifies their checksums, copies the required firmware files to `/lib/firmware`, and sets up the NVIDIA driver builder via RPM Fusion. Piping scripts from the internet directly into a root shell is a pattern I personally find a bit sketchy (despite it being quite common), so I actively encourage you to read the script rather than just taking my word for it. If you prefer, download it first, inspect it, and run it manually. A more official (but also more expensive to maintain) distribution method like a COPR repository was never set up because this repo was always intended as a temporary stopgap until the upstream kernel merge was complete, which has now happened.
- The kernel patches are publicly visible in [`patches/`](patches/).
- You can [build the patched kernel yourself](docs/self_compile.md) to verify.

In short: the build process is transparent and auditable, the downloads are checksum-verified, and the script itself is short and readable. You are not being asked to trust a black box.

> [!NOTE]
> The final mt7927 WiFi+BT driver is included in all 7.2+ kernels. As such, the logic to separately add the mediatek patch from the `patches/mt7927/` folder has now been removed from the build script. If you want to audit the version of the GitHub actions script that was used to make previous releases, please use the commit history.
> Note that for releases 7.2.4-7.2.6 here, I temporarily used an empty mediatek file (v2.15) as a placeholder before I properly edited the build script, so the above only applies starting with release 7.2.7 from this repo.

### Why does a guide about fixing audio also cover NVIDIA drivers and Secure Boot?
The patched kernel replaces your distribution's stock kernel, which means anything that was tied to it (NVIDIA drivers built against it, Secure Boot signatures covering it) needs to be updated alongside it. These steps aren't unrelated; they're the predictable consequences of swapping the kernel. The guide covers them using Fedora's standard tooling to give everyone a known-good baseline.
If you already have a working setup that differs, you're welcome to adapt the relevant steps accordingly.
Conversely, if unsure, it's recommended to follow the instructions in this repo, as everything here has been carefully validated on a stock Fedora install (Fedora derivatives/immutable spins are mostly untested, see FAQ entries below).

### Black screen issues
If you see a black screen with a cursor or bar in the top left corner after selecting the patched kernel in the GRUB boot menu, the most likely cause is Secure Boot preventing the patched kernel from loading, as it is unsigned (unlike the stock Fedora kernel).
A black screen can also indicate a GPU driver initialization failure. 

To find out which is it, follow these steps in order.

> [!WARNING]
> If you dual boot Windows, ***before changing any BIOS setting***, go to https://account.microsoft.com/devices/recoverykey and make sure you have your BitLocker recovery key saved and noted down. Windows will ask for it e.g. after disabling Secure Boot, so make sure you're not locked out.

1. Check if Secure Boot is enabled in the BIOS settings (it will be if your machine came with Windows and you haven't disabled SB yet); if so, disable SB and try booting the patched kernel. If this works, Secure Boot was the issue.
2. If the above doesn't fix the black screen, the issue is likely GPU driver related. With Secure Boot still disabled, try the following:
- Access the GRUB menu by quickly and repeatedly pressing `ESC` during boot;
- Highlight with the arrow keys the patched kernel, then press `e`;
- Add `nomodeset` to the end of the line starting with `linux`, then save by pressing `CTRL+X` or `F10`.

These steps disable GPU mode setting entirely. If the OS boots with this parameter, the issue is driver related. In this case, boot back into the stock kernel and run `sudo akmods --force` to check whether the NVIDIA driver built correctly for the patched kernel, then reboot and try starting the patched kernel from the GRUB menu again.
Please note that changes to the boot parameters made using the steps above are temporary and are reset at every reboot, so to test if rebuilding the driver worked, you don't have to manually remove the `nomodeset` parameter; booting normally suffices.

### Fedora derivatives
On mutable Fedora derivatives such as Nobara, the automated install script will work for the kernel and firmware steps but will skip the NVIDIA driver installation, as these distros typically ship their own driver stack. At least one user has [successfully installed the patch on Nobara 43](https://github.com/nadimkobeissi/16iax10h-linux-sound-saga/issues/55#issuecomment-4416042264); if you try it on a derivative and it works, please open an issue and share what you did.

### Immutable Fedora spins and derivatives
It should be possible to use the patched kernel on immutable distributions by installing the RPMs with `rpm-ostree` instead of `dnf`. However, a proper setup will likely require rebasing your image to include both the patched kernel and the necessary firmware binaries. While the former is likely achievable with `rpm-ostree`, the latter is less straightforward and not something I have explored. Similarly, the steps in the [self-compile guide](docs/self_compile.md) should work if performed inside a container. If you're on a distro like Bazzite, feel free to try it out, and if you do get it working, please open an issue and share what you did so I can update the main guide!

### Will this patch work on other laptops?
Please read [this guide](docs/will_this_patch_work_on_other_laptops.md) to check whether your laptop's hardware configuration can be supported by the AW88399 HDA side-codec driver.

---
## Credits

### Audio patch

This project would not exist without the contributions of many people.

The original Intel audio driver work was done by **Yakov Till (Lyapsus)** and **Nadim Kobeissi** at [nadimkobeissi/16iax10h-linux-sound-saga](https://github.com/nadimkobeissi/16iax10h-linux-sound-saga). Lyapsus wrote the initial working prototype that proved the HDA side codec approach, and Nadim organized the bounty effort that brought the community together.

Building on their work, I (**Marco Giunta**) reworked the patch into an upstream-ready driver: porting to the AMD platform (by fixing volume controls at the correct legacy HDA kernel level, replacing the original Intel-only forced SOF mode + userspace pipewire workarounds), extracting a shared library from the existing ASoC driver, fixing volume controls via DAC rerouting, fixing internal mic calibration, adding per-model quirk infrastructure with ACPI subsystem ID matching, removing unused code, fixing a firmware reload bug on suspend, and navigating the upstream submission process through to acceptance into the Linux kernel by multiple maintainers.

Regarding userspace level, I explored the cause of the bleeding jack issue by reverse engineering parts of the Windows driver, built Fedora-specific automation tools for this repo specifically, and wrote extensive documentation for this repo as well as Nadim's.

For some historical references, see issues [#30](https://github.com/nadimkobeissi/16iax10h-linux-sound-saga/issues/30#issuecomment-4176726805), [#34](https://github.com/nadimkobeissi/16iax10h-linux-sound-saga/issues/34), [#55](https://github.com/nadimkobeissi/16iax10h-linux-sound-saga/issues/55), [#65](https://github.com/nadimkobeissi/16iax10h-linux-sound-saga/issues/65), as well as the [upstream folder's readme](upstream/README.md).

The upstream patches can be viewed on the lore archives:
- [v1 (ASoC library, patches 1-5)](https://lore.kernel.org/linux-sound/DS7PR19MB77247D9AD698CF0FF37DB58BFCC62@DS7PR19MB7724.namprd19.prod.outlook.com/T/#t)
- [v2 (HDA driver + realtek fixups + SMI I2C entries, patches 6-8)](https://lore.kernel.org/linux-sound/DS7PR19MB7724AB9AA5096BF2F00014B0FCCA2@DS7PR19MB7724.namprd19.prod.outlook.com/T/#t)

#### Individual contributions

This project would have never happened without the help of several amazing people. I am personally indebted especially to these awesome people (in approximately chronological order):

- Nadim Kobeissi ([@nadimkobeissi](https://github.com/nadimkobeissi)): started this project, conducted the initial investigation, organized the bounty effort, and tested on the original 16IAX10H. I am especially thankful to Nadim for trusting me with the keys of this kingdom.
- Yakov Till ([@Lyapsus](https://github.com/Lyapsus)): wrote the initial working prototype driver that proved the approach and provided the foundation for everything that followed. Without his work, none of this would have been possible. I am also thankful for the fruitful discussions.
- [@philstopford](https://github.com/philstopford) and [@gluceri](https://github.com/gluceri): helped add non-Intel/16AFR10H support, tested volume controls fix, reported the mic calibration issue and tested the fix, and were the first people to test my contributions (and more generally to believe in me).
- [@msteele](https://github.com/msteele): reported the second 16AFR10H codec SSID early
- Xia Yun'an ([@imitoy](https://github.com/imitoy)): helped add Y9000P support, extensively tested all iterations of the upstream patch series, helped during the first contact with AWINIC for the upstream firmware submission, tested later driver refinements (e.g. firmware file name parsing, proper BSTS override ported from the Android driver) as well as other Legion related things (e.g. providing HID logs from the keyboard EC), setup the [Arch equivalent of this repo](https://github.com/imitoy/linux-legion-audio-fix), and probably more things I am forgetting. I will always be grateful for imitoy's relentless support in the quest to improving Linux support for these Legions.
- Munzir Taha ([@munzirtaha](https://github.com/munzirtaha)): reported the firmware reload bug and SOF/mic profile issues, tested the upstream patch series, and provided consistently detailed diagnostic reports (most eagle-eyed tester ever).
- [@ZephyrSober](https://github.com/ZephyrSober), [@bash-shabash](https://github.com/bash-shabash), [@tduck1equack](https://github.com/tduck1equack): helped add R9000P ADR10 support by reporting the PCI SSID collision and testing the fix
- [@287433](https://github.com/287433): helped add support for the R9000P ADR10H by reporting its IDs
- [@LifeMoroz](https://github.com/LifeMoroz): helped add support for the R9000P AFR10 by reporting its IDs
- Finally, I extend my thanks to everyone who contributed time, energy, logs, codec dumps, money to the bounty, or simply reported their experience (especially those who did so before I joined the project)

If you helped me personally but I forgot to mention you by name, please know it's not for lack of gratitude; this project had many hands, and every contribution mattered. I may simply be misremembering something from the past ~8 months.

It's been an amazing journey; I learned a lot, got to meet and collaborate with many wonderful people, and I'm grateful to everyone who made it possible. If in the future we need to fix something, add support for new devices, or extend the driver to new hardware configurations, please don't hesitate to contact me. In the meantime, I will keep supporting the combined patch for kernels 7.1 and 7.2 until 7.3 ships with the driver built in.

<details>
<summary>Original credits from Nadim Kobeissi's repository</summary>

> Fixing this issue required weeks of intensive work from multiple people.

> Virtually all engineering groundwork was done by [Lyapsus](https://github.com/Lyapsus). Lyapsus improved an incomplete kernel driver, wrote new kernel codecs and side-codecs, and contributed much more. I want to emphasize his incredible kindness and dedication to solving this issue. He is the primary force behind this fix, and without him, it would never have been possible.

> I ([Nadim Kobeissi](https://nadim.computer)) conducted the initial investigation that identified the missing components needed for audio to work on the 16IAX10H on Linux. Building on what I learned from Lyapsus's work, I helped debug and clean up his kernel code, tested it, and made minor improvements. I also contributed the solution to the volume control issue documented in Step 8, and wrote this guide.

> Gergo K. showed me how to extract the AW88399 firmware from the Windows driver package and install it on Linux, as documented in Step 1.

> [Richard Garber](https://github.com/rgarber11) graciously contributed [the fix](https://github.com/nadimkobeissi/16iax10h-linux-sound-saga/issues/19#issuecomment-3594367397) for making the internal microphone work.

> [Marco Giunta's fork](https://github.com/marco-giunta/legion-pro7-gen10-audio) reworked all of the above engineering effort into a much more mature patch, and was reintegrated into this repository as of Linux 6.19.10.

> Sincere thanks to everyone who [pledged](https://github.com/nadimkobeissi/16iax10h-linux-sound-saga/blob/main/PLEDGE.md) a reward for solving this problem.
</details>

### mt7927 patch (pre-7.2 releases)
All credit goes to [jetm and contributors](https://github.com/jetm/mediatek-mt7927-dkms); I haven't made any meaningful changes to their work. The only difference between their repo and the contents of my [patches/mt7927](patches/mt7927) folder is that I repackaged the split patches in a single file, since this repo is focused on building a patched kernel rather than upstream review or DKMS packaging.

### Lenovo Legion Spectrum keyboard brightness driver

[All credit for reverse engineering the USB HID protocol goes to the LenovoLegionToolkit project](https://github.com/LenovoLegionToolkit-Team/LenovoLegionToolkit/tree/master) (no actual code from that project was used in [patches/extras](patches/extras), just the knowledge about the protocol).

---
## License
Licensed under the GNU General Public License v2.0 only. See [LICENSE](LICENSE).
