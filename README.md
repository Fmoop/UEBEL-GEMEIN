# ÜBEL&GEMEIN by FMooP

The first instrument in FMooP’s Microverse – Synth series. A compact virtual-analog mono/duo instrument for MPC and Force, built around a tactile six-page interface and a curated bank of 33 sounds.

![OSC page (SDK-rendered preview)](screenshot.png)

## Features

- Two oscillators, sub oscillator and noise, PWM and hard sync.
- Mono/duo modes, resonant low-pass filter, VCF and VCA envelopes, two LFOs.
- Analog-style character, stereo chorus and tempo-sync arpeggiator with hold.
- Six pages: OSC, MOD, VCF, VCA/MIX, ARP, SETTINGS; up to eight Q-Link controls per page.
- 33 factory programs with visible category prefixes: IN (init), BS (bass), LD (lead), PL (pluck), PD (pad character), AR (arpeggiator), FX (effects), DR (drone).
- Native VST2 program selection. No external preset files, samples or ROMs required.

## Downloads

Use the [Releases](https://github.com/Fmoop/UEBEL-GEMEIN/releases) page.

- [Standalone SDK package](https://github.com/Fmoop/UEBEL-GEMEIN/releases/download/v1.0.1042/UEBEL-GEMEIN-1.0.1042-mpc-sdk.zip)
- [Optional desktop package](https://github.com/Fmoop/UEBEL-GEMEIN/releases/download/v1.0.1042/UEBEL-GEMEIN-1.0.1042-desktop-all.zip)
The first public release is **1.0.1042**. [Open MPC catalog submission #1906](https://github.com/open-mpc/mpc-vst-plugins/pull/1906) has passed the automated catalog pre-check with no findings as of 21 December 2026; maintainer approval and publication remain pending. The OSC page image is an SDK-rendered preview, not a hardware photograph.

| Platform | Status |
| --- | --- |
| Akai Force, firmware 3.11.0 | Developer-reported hardware test passed |
| MPC One (Gen2), firmware 3.11.0 | Developer-reported hardware test passed |
| MPC3 Desktop on Windows | Developer-reported test passed; Windows version, architecture and host version not specified |
| Other MPC Gen1/Gen2 devices | ARM32/ARM64 compiled; individual devices not tested |
| MPC Desktop Windows x64 / ARM64 | Cross-compiled, unsigned; Windows runtime test passed, but architecture-specific validation is not established |
| MPC Desktop macOS Apple Silicon / Intel | Cross-compiled, not notarized; no macOS runtime test reported |

Standalone requires OS 3.10.1+ and External Plugin Support; desktop requires MPC Desktop 3.10.2+.
The standalone SDK asset is intended for Open MPC catalog conversion. Desktop builds are a separate optional archive, not catalog-installed desktop packages. macOS may reject the downloaded build due to missing Developer ID/notarization; Windows policies may reject the unsigned DLL. See INSTALL.txt.

Back up projects and user presets before updating. Replace the previous instrument folder rather than merging it. Restart the host and load the instrument in a new project for your first test.

## Licence and support

Free closed-source freeware developed by **FMooP**. See LICENSE and THIRD-PARTY-NOTICES.txt.
The private DSP source is not published. This is an independent third-party plugin, not endorsed by a hardware manufacturer.
Please report bugs here or through the Open MPC community.

For bug reports, feature requests and troubleshooting, see [FMooP support guidelines](SUPPORT.md) and [GitHub Issues](https://github.com/Fmoop/UEBEL-GEMEIN/issues).
