# Installation: ÜBEL&GEMEIN 1.0.1047

Standalone only: Akai Force (ARM32) and MPC One Gen 2 (ARM64). Requires MPC OS 3.10.1 or later; 3.11.0 is the target firmware. No Windows/macOS binary is included.

## Option 1: Open MPC Plugin Manager (MPC OS 3.11+)

1. Turn on both `Enable Enhancements` and `External Plugin Support` in Preferences > Enhancements (Beta).
2. Open the Open MPC Plugin Manager app. Refresh its catalog and search for ÜBEL&GEMEIN by FMooP.
3. When version 1.0.1047 is listed, choose Install or Update. The manager selects the correct CPU architecture.
4. Restart if requested, load a Plugin program and select ÜBEL&GEMEIN in External Plugins.

The catalog processes the SDK archive into separate architecture-specific packages. The release may appear before the catalog propagation completes.

## Option 2: Direct installation

1. Download the manual standalone archive from the [release](https://github.com/Fmoop/UEBEL-GEMEIN/releases/tag/v1.0.1047) and extract it.
2. Save your projects. Back up your existing plugin folder outside the scan path and close the MPC/Force host before updating.
3. Copy the complete folder named `FMooP - VST - ÜBEL&GEMEIN` into `VST2 Plugins` at the root of your SD card, USB drive or internal storage. Replace the old folder rather than merging files. Do not retain duplicate copies inside scanned locations.
4. Turn on both `Enable Enhancements` and `External Plugin Support` in Preferences > Enhancements (Beta).
5. Reconnect the storage and restart the device. Create a Plugin program and select ÜBEL&GEMEIN under External Plugins.

The same folder contains both ARM32 and ARM64 libraries. The host chooses the correct library; no Windows installer, SSH, or separate computer-side plugin is needed.

## After updating

- Check the six pages (OSC, MOD, VCF, VCA/MIX, ARP, SETTINGS), Q-Links, preset selection and audio output.
- Save and reopen a test project.
- If the plugin fails to appear, check External Plugin Support, the folder name and duplicate installations, then restart.
- To roll back, remove the new folder and restore the backed-up folder, then restart. Keep your saved projects and presets.

## Release asset types

- `UEBEL-GEMEIN-1.0.1047-mpc-sdk.zip`: canonical Akai SDK payload for Open MPC catalog conversion; contains one plugin folder with plugin.json, version.xml, both ARM libraries and skins.
- `UEBEL-GEMEIN-1.0.1047-Force-MPC-Standalone.zip`: manual installation archive with identical plugin payload and installation instructions.

See the [Open MPC installation guide](https://open-mpc.github.io/install.html) for Plugin Manager setup.
