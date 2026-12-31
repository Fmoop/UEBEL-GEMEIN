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

## Current release: 1.0.1046

Standalone GUI update: flush graphite encoders without black mounting rings, uninterrupted panel lines, improved display padding and label spacing. The ARM DSP binaries and Q-Link assignments are unchanged.

- [Standalone SDK package](https://github.com/Fmoop/UEBEL-GEMEIN/releases/download/v1.0.1046/UEBEL-GEMEIN-1.0.1046-mpc-sdk.zip)
- [Manual installation package](https://github.com/Fmoop/UEBEL-GEMEIN/releases/download/v1.0.1046/UEBEL-GEMEIN-1.0.1046-Force-MPC-Standalone.zip)
- [Installation and update guide](INSTALL.md)
- [Open MPC Plugin Catalog](https://open-mpc.github.io/)

The current release contains ARM32 and ARM64 standalone libraries only; no Windows or macOS build. Earlier releases remain available in the release history.

| Platform | Validation |
|---|---|
| Akai Force (ARM32) | 1.0.1044 hardware test reported passed; 1.0.1046 offline package checks passed |
| MPC One Gen 2 (ARM64) | 1.0.1044 hardware test reported passed; 1.0.1046 offline package checks passed |
| Other standalone devices | Not individually hardware-tested |

1.0.1046 has been authorized for release by the developer; a separate hardware-test result for this revision has not been recorded. The image is a rendered preview, not a hardware photograph.

## Licence and support

Free closed-source freeware developed by **FMooP**. See LICENSE and THIRD-PARTY-NOTICES.txt.
The private DSP source is not published. This is an independent third-party plugin, not endorsed by a hardware manufacturer.
For bug reports, feature requests and troubleshooting, see [FMooP support guidelines](SUPPORT.md) and [GitHub Issues](https://github.com/Fmoop/UEBEL-GEMEIN/issues).
