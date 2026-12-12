# Marstek Custom

Custom Home Assistant integration for Marstek energy storage systems.

This repository contains a community-maintained version of the Marstek integration with additional functionality and device-specific improvements.

## Installation via HACS

1. Open HACS in Home Assistant.
2. Open the Integrations section.
3. Open the three-dot menu and select Custom repositories.
4. Add this repository URL:

   `https://github.com/mankoroman/ha-marstek-custom`

5. Select **Integration** as the category.
6. Click Add.
7. Find **Marstek Custom** in HACS and download it.
8. Restart Home Assistant when prompted.
9. Add or configure the Marstek integration under Settings → Devices & services.

## Features

- Local communication with Marstek devices.
- Operating mode selection.
- Depth of Discharge control.
- Bluetooth advertising control.
- LED control.
- Device sensors and diagnostics.

Available entities and features depend on the connected Marstek device model and firmware.

## Important

- This is an independently maintained community repository.
- Do not install another repository providing the same `marstek` integration domain alongside this one.
- Back up your Home Assistant configuration before updating integrations.
- Device settings should only be changed intentionally.

## Issues and support

Report bugs and compatibility issues through the
[GitHub Issues](https://github.com/mankoroman/ha-marstek-custom/issues) page.

## Attribution

This project builds on the Marstek Home Assistant integration.
Marstek names and brand assets remain the property of their respective owner.
