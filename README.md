# gemini-pda-qemu

An emulated Gemini PDA. It is a QEMU machine for the Gemini, a 2018 pocket computer with a keyboard and a
MediaTek MT6797 chip. It boots the real device's boot image unmodified and takes its Arch Linux system to
the desktop, so that both can be tried before they touch a Gemini.

**See the real one** at [pdalinux.com](https://pdalinux.com).

**It is not a Gemini.** The model is our understanding of the chip, mistakes included. Nothing seen in it
counts as a fact about the hardware, and a pass never replaces a test on the device.

| Modelled | Not modelled |
| --- | --- |
| Ten CPUs, interrupts, timers, the boot loader's handoff | Timing, power, heat and clock speeds |
| microSD and eMMC | Sleep |
| Display, touch and the Mali GPU | Wi-Fi, Bluetooth, GPS and the modem |
| Keyboard, power-off | Sound and the camera |
| The USB network to the host | USB devices |

What each block is based on, what was tested and what is known to be wrong are in the
[experiment record](https://github.com/ixoo/gemini-pda-experiments/tree/main/2026-12-12-gemini-qemu).

## Build it

```sh
./build.sh
```

It fetches QEMU 11.1.4 from its own site, checks the commit, adds the machine and builds under the
ignored `artifacts/qemu`. It needs git, python3, dtc's libfdt, glib, pixman, libslirp and libpng, about
1 GB of disk and, the first time, some ten minutes. It has been built on a Mac with Apple silicon, and
on GitHub's arm Linux runners with Ubuntu 24.04, where gemini-pda-arch tests each release with it.

## Use it

The released boot image is `usr/lib/gemini/boot2.img` in the `gemini-boot` package, among the
[packages of gemini-pda-arch](https://github.com/ixoo/gemini-pda-arch/releases/tag/packages).

```sh
./run.sh BOOT_IMAGE
```

The serial console is your terminal, and Ctrl-A X quits. `artifacts/qemu/unmodelled.log` lists the registers
the guest touched that the model does not know.

The root is an image of a microSD card that `gemini-install` made and no Gemini has started yet. There is
none to download. Its first start installs the packages, which takes about ten minutes here, and asks a
few questions; do that once, then test the result as often as you like. A test takes about three minutes,
prints PASS or FAIL, and never writes to the root image:

```sh
./try-root.py BOOT_IMAGE root.qcow2 /tmp/first --first-boot prepared.qcow2
./try-root.py BOOT_IMAGE prepared.qcow2 /tmp/run1
```

To look and type yourself, make an overlay of the prepared root, with the `qemu-img` of an installed QEMU,
and a blank eMMC:

```sh
qemu-img create -f qcow2 -F qcow2 -b "$PWD/prepared.qcow2" try.qcow2
./emmc.py emmc.img
./run.sh BOOT_IMAGE -drive if=sd,index=0,format=raw,file=emmc.img \
    -drive if=sd,index=1,format=qcow2,file=try.qcow2 -display cocoa
```

The window is the panel as it is mounted, 1080x2160, so its picture runs sideways. The mouse button is a
finger. On a Mac, `-M metal=on` at the end draws large GPU jobs with the Mac's GPU. Elsewhere, use another
`-display`.

## The files

| File | What it does |
| --- | --- |
| [qemu/](qemu) | The machine, and the few changes QEMU itself needs |
| [build.sh](build.sh), [run.sh](run.sh) | Build it and boot an image |
| [try-root.py](try-root.py) | The test, with [guest/check](guest/check) and the complaints it accepts, [expected.txt](expected.txt) |
| [emmc.py](emmc.py) | Makes a blank eMMC |
| [dmesg.py](dmesg.py) | Reads the guest's whole kernel log from its memory |
| [compare.sh](compare.sh), [probes.sh](probes.sh) | Compare two kernel logs |

## Not for upstream QEMU

QEMU [declines contributions](https://www.qemu.org/docs/master/devel/code-provenance.html) that include or
derive from AI-generated content. This model was written with an AI assistant, so it stays here.

## License

The machine in `qemu/` is GPL-2.0-or-later, as QEMU's own files are ([COPYING](COPYING)). The scripts are MIT
([LICENSE](LICENSE)). QEMU itself is fetched, not included. This project is not affiliated with Planet
Computers, MediaTek or QEMU.
