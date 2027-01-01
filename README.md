# ÜBEL&GEMEIN by FMooP

The first instrument in FMooP’s Microverse – Synth series. A compact virtual-analog mono/duo instrument for MPC and Force, built around a six-page interface and a curated bank of 33 sounds.

![OSC page (rendered GUI preview)](screenshot.png)

## Features

- Two oscillators, sub oscillator and noise, PWM and hard sync.
- Mono/duo modes, resonant low-pass filter, VCF and VCA envelopes, two LFOs.
- Analog-style character, stereo chorus and tempo-sync arpeggiator with hold.
- Six pages: OSC, MOD, VCF, VCA/MIX, ARP, SETTINGS; up to eight Q-Link controls per page.
- 33 factory programs with category prefixes: IN, BS, LD, PL, PD, AR, FX, DR.
- Native VST2 program selection. No external preset files, samples or ROMs required.

## Release 1.0.1047

The six module buttons now sit on a shared strip below the controls, clear of the chassis screws. The graphite knobs use light pointers and red value arcs. The preview shows the OSC page rendered with SDK 1.2, not a photograph of a device.

This is an interface update. Both ARM libraries and the Q-Link map are byte-identical to [1.0.1046](https://github.com/Fmoop/UEBEL-GEMEIN/releases/tag/v1.0.1046). The internal VST build remains 1042, UID `UbGm`. All 33 programs are built in.

## Downloads and installation

- [Manual installation for Force and MPC](https://github.com/Fmoop/UEBEL-GEMEIN/releases/download/v1.0.1047/UEBEL-GEMEIN-1.0.1047-Force-MPC-Standalone.zip)
- [SDK package for the Open MPC catalog](https://github.com/Fmoop/UEBEL-GEMEIN/releases/download/v1.0.1047/UEBEL-GEMEIN-1.0.1047-mpc-sdk.zip)
- [Installation and rollback](INSTALL.md) · [SHA-256 checksums](SHA256SUMS.txt) · [Open MPC catalog](https://open-mpc.github.io/)

The catalog updates separately from GitHub. Check the version in Plugin Manager before installing. Only standalone ARM32 and ARM64 libraries are included. Verify downloads against the checksums; these archives are not digitally signed.

## Validation

| Device | Architecture | Target firmware | 1.0.1047 hardware test |
|---|---|---|---|
| Akai Force | ARM32 | 3.11.0 | Pending |
| MPC One Gen 2 | ARM64 | 3.11.0 | Pending |

The SDK host simulator ran both libraries under QEMU at 44.1, 48 and 96 kHz. Strict SDK validation and the catalog package checks passed. The local installer test needed an XML-aware path comparison for the ampersand in the name. No installer code was changed. See [validation details](validation.json) and [earlier device reports](tested.json).

## Licence and support

Free closed-source freeware developed by **FMooP**. See LICENSE and THIRD-PARTY-NOTICES.txt.
The private DSP source is not published. This is an independent third-party plugin, not endorsed by a hardware manufacturer.
For bug reports, feature requests and troubleshooting, see [FMooP support guidelines](SUPPORT.md) and [GitHub Issues](https://github.com/Fmoop/UEBEL-GEMEIN/issues).
