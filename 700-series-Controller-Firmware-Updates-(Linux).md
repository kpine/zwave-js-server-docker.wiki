<!-- omit in toc -->
# Overview

This guide describes where to download Over-The-Wire (OTW) firmware upgrade files for Z-Wave 700 and 800-series controllers, and how to flash the controllers using freely available tools.

If using unofficial tools does not appeal to you, stop now and follow your vendor's official instructions, or contact them directly for support. See [Disclaimer](#disclaimer).

<!-- omit in toc -->
## Table of Contents

- [Disclaimer](#disclaimer)
- [Firmware Downloads](#firmware-downloads)
  - [Aeotec Z-Stick 7 or Z-Pi 7](#aeotec-z-stick-7-or-z-pi-7)
  - [Everspring SA370](#everspring-sa370)
  - [HomeSeer SmartStick+ G3](#homeseer-smartstick-g3)
  - [Silicon Labs UZB-7 (SLUSB001A)](#silicon-labs-uzb-7-slusb001a)
  - [Z-Wave.Me RaZberry 7](#z-waveme-razberry-7)
  - [Zooz ZST10 700 Z-Wave Stick](#zooz-zst10-700-z-wave-stick)
  - [Zooz ZST39 800 Long Range Z-Wave Stick](#zooz-zst39-800-long-range-z-wave-stick)
  - [Other Downloads](#other-downloads)
- [Firmware Update Instructions](#firmware-update-instructions)
  - [Z-Wave JS UI Update](#z-wave-js-ui-update)
  - [Home Assistant Z-Wave Integration Update](#home-assistant-z-wave-integration-update)
  - [Z-Wave JS Flash Utility Update](#z-wave-js-flash-utility-update)
  - [Docker Flash Update](#docker-flash-update)

# Disclaimer

:warning: While much effort has been made to provide accurate and up-to-date information and instructions, use this guide at your own risk. No warranty is implied nor will the author be liable for any damages arising from the use of this guide.

# Firmware Downloads

The latest certified release is **7.18.4** via the [Gecko SDK v4.1.4](https://github.com/SiliconLabs/gecko_sdk/releases/tag/v4.1.4). Not all manufacturers support the latest version.

Most controllers use the stock firmware images distributed by Silicon Labs via the Gecko SDK, and vendors may distribute these identical files on their own websites. The Gecko SDK firmware may be newer than what some vendors officially provide, and in many cases you can just install these newer versions without issue. However, contact your vendor's support before installing an unsupported version from a newer Gecko SDK, there may be reasons why they haven't updated to the latest.

Some controllers use custom firmware that is not the same as the Gecko SDK firmware. Be sure to confirm whether your device uses a custom firmware or not before downloading and installing files from other sources.

We recommend always using the vendor provided files and versions to reduce the risk of bricking your controller. Use other versions and files at your own risk.

The following are the officially supported firmware versions and download links for well known controllers:

| Products | Version | Download URL | md5sum |
|---|---|---|---|
| Aeotec Z-Stick 7<br>Aeotec Z-Pi 7 | 7.18.1 | [Download](https://aeotec.freshdesk.com/helpdesk/attachments/6161386743) | `abbc9a40ab1eaaef0b3cc4fa1daed366` |
| HomeSeer SmartStick+ G3 | 7.18.2 | [Download](https://homeseer.com/updates4/zwave_ncp_serial_api_controller_BRD4202A_7_18_2.gbl) | `a39fe3dbe638e1d021c2049d9f450e4a` |
| Silicon Labs UZB-7 (SLUSB001A) | 7.18.4 | [Download](https://github.com/SiliconLabs/gecko_sdk/raw/v4.1.4/protocol/z-wave/Apps/bin/gbl/zwave_ncp_serial_api_controller_BRD4206A.gbl) | `243e8f3b99ee636c893694fbb6291dac` |
| Zooz ZST10 700 Z-Wave Stick | 7.18.1 | [Download](https://www.getzooz.com/firmware/ZST10_700_7_18_1_US.zip) | `03b6939d350b14289ce7fdee250cfeca` |
| Zooz ZST39 800 Long Range Z-Wave Stick | 7.18.3 | [Download](https://www.support.getzooz.com/kb/article/1158-zooz-ota-firmware-files/) | `239008bb7111b323b29dcedbdcde372c` |

Before flashing any firmware, verify the checksum of the downloaded file with the `md5sum` utility and compare with the values listed here.

For further details, select your product:

<!-- no toc -->
- [Aeotec Z-Stick 7 or Z-Pi 7](#aeotec-z-stick-7-or-z-pi-7)
- [Everspring SA370](#everspring-sa370)
- [HomeSeer SmartStick+ G3](#homeseer-smartstick-g3)
- [Silicon Labs UZB-7 (SLUSB001A)](#silicon-labs-uzb-7-slusb001a)
- [Z-Wave.Me RaZberry 7](#z-waveme-razberry-7)
- [Zooz ZST10 700 Z-Wave Stick](#zooz-zst10-700-z-wave-stick)
- [Zooz ZST39 800 Long Range Z-Wave Stick](#zooz-zst39-800-long-range-z-wave-stick)

For alternative download options, see [other downloads](#other-downloads).

Missing a product? Is a version out of date? Let us know by [submitting an issue](https://github.com/kpine/zwave-js-server-docker/issues/new).

## Aeotec Z-Stick 7 or Z-Pi 7

The Z-Stick 7 and Z-Pi 7 controllers are a BRD4206A radio board (EFR32ZG14 chipset).

See [Update Z-Stick 7 with Windows](https://aeotec.freshdesk.com/support/solutions/articles/6000252296-update-z-stick-7-with-windows) or [Update Z-Stick 7 with Raspian OS / RPi](https://aeotec.freshdesk.com/support/solutions/articles/6000252997-update-z-stick-7-through-raspian-os) for the official Aeotec update instructions.

Supported version: **7.18.1**

- [Download](https://aeotec.freshdesk.com/helpdesk/attachments/6161386743) from Aeotec

*MD5 checksum:* `abbc9a40ab1eaaef0b3cc4fa1daed366`

## Everspring SA370

The Everspring SA370 controller uses a ZGM130S module. There are currently no official update instructions or downloads available.

Known working version: **7.17.2**

- [Download](https://github.com/SiliconLabs/gecko_sdk/raw/v4.0.2/protocol/z-wave/Apps/bin/gbl/ZW_SerialAPI_Controller_7_17_2_406_ZGM130S_REGION_US.gbl) from Silicon Labs

*MD5 checksum:* `6cc0961168d209221869bdfd64d5a138`

This device may use the same files as the HomeSeer SmartStick+ G3 and Zooz ZST10 700 since it shares the same Z-Wave module. *Use those files at your own risk!*

## HomeSeer SmartStick+ G3

The SmartStick+ G3 controller is a BRD4202A radio board (ZGM130S module).

See [Updating SmartStick+ Firmware](https://docs.homeseer.com/products/interfaces/smartstick+/updating-smartstick+-firmware) for the official HomeSeer update instructions. The latest versions are always available at [Firmware Downloads](https://homeseer.com/current-downloads/).

Supported version: **7.18.2**

- [Download](https://homeseer.com/updates4/zwave_ncp_serial_api_controller_BRD4202A_7_18_2.gbl) from HomeSeer

*MD5 checksum:* `a39fe3dbe638e1d021c2049d9f450e4a`

A bundle containing the latest firmware file and the PC Controller software is also available for [download](https://homeseer.com/updates4/PC-Controller-SmartStick-G3.zip). This is an easy alternative if a Windows PC is available.

## Silicon Labs UZB-7 (SLUSB001A)

The UZB-7 controller is a BRD4206A radio board (EFR32ZG14 chipset).

See [Z-Wave 700: OTW of Controller](https://community.silabs.com/s/article/z-wave-700-otw-of-controller) or [Z-Wave 700: Programming UZB7 Controller Stick](https://community.silabs.com/s/article/z-wave-700-programming-uzb7-controller-stick) for official Silicon Labs update instructions. As this is a developer reference board with no official support, the latest version of firmware is listed.

Latest version: **7.18.4**

- [Download](https://github.com/SiliconLabs/gecko_sdk/raw/v4.1.4/protocol/z-wave/Apps/bin/gbl/zwave_ncp_serial_api_controller_BRD4206A.gbl) from Silicon Labs

*MD5 checksum:* `243e8f3b99ee636c893694fbb6291dac`

## Z-Wave.Me RaZberry 7

:warning: The RaZberry 7 controllers use custom firmware. Do not follow this guide or use any of the referenced firmware files. Visit [UZB/RaZberry Firmwares](https://z-wave.me/support/uzbrazberry-firmwares/) for firmware and support.

## Zooz ZST10 700 Z-Wave Stick

The Zooz ZST10 700 Z-Wave Stick controller is a BRD4202A radio board (ZGM130S module).

See [How to Perform an OTA Firmware Update on Your ZST10 700 Z-Wave Stick](https://www.support.getzooz.com/kb/article/931-how-to-perform-an-ota-firmware-update-on-your-zst10-700-z-wave-stick/#) for the official Zooz update instructions.

Supported version: **7.18.1**

- [Download](https://www.getzooz.com/firmware/ZST10_700_7_18_1_US.zip) from Zooz

Don't forget to unzip the download, which contains the actual `gbl` file.

*MD5 checksum:* `03b6939d350b14289ce7fdee250cfeca`

## Zooz ZST39 800 Long Range Z-Wave Stick

The Zooz ZST39 800 Long Range Z-Wave Stick is an 800-series controller, with an unknown radio board (EFR32ZG23A chipset).

This device uses a custom firmware, so you should not use any of the generic Silicon Labs firmware.

The firmware file is not posted publicly. You must sign up for a [support account](https://www.support.getzooz.com/?login=1) and register your device. Once approved, you will have access to the [Zooz OTA Firmware Files](https://www.support.getzooz.com/kb/article/1158-zooz-ota-firmware-files/) page where the firmware can be downloaded.

Supported version: **7.18.3**

- [Download](https://www.support.getzooz.com/kb/article/1158-zooz-ota-firmware-files/) from Zooz

*MD5 checksum:* `239008bb7111b323b29dcedbdcde372c`

## Other Downloads

### By Radio Board

If you know your device's radio board identifier you can download the file directory from Silicon Labs on GitHub, from the [gbl directory](https://github.com/SiliconLabs/gecko_sdk/tree/v4.1.4/protocol/z-wave/Apps/bin/gbl). Use the file filter and filter by string `zwave_ncp_serial_api_controller_.gbl`. Do not use the files ending in `v255`, these are for developer testing purposes only.

With the 7.18 SDK, firmware files are no longer designated by chipset or module identifiers. Instead, the files are specific to radio boards. There are a variety of chipsets and radio boards a manufacturer can choose from. Verify with the vendor of your controller which radio board and firmware file is the correct one.

Latest firmware downloads for common board IDs:

- [BRD4202A](https://github.com/SiliconLabs/gecko_sdk/raw/v4.1.4/protocol/z-wave/Apps/bin/gbl/zwave_ncp_serial_api_controller_BRD4202A.gbl) - *MD5 checksum:* `a9bde521d27c065f7a867b7ff94b0c05`
- [BRD4206A](https://github.com/SiliconLabs/gecko_sdk/raw/v4.1.4/protocol/z-wave/Apps/bin/gbl/zwave_ncp_serial_api_controller_BRD4206A.gbl) - *MD5 checksum:* `243e8f3b99ee636c893694fbb6291dac`

### Zip Archive Download

Download the [demo-applications.zip](https://github.com/SiliconLabs/gecko_sdk/releases/download/v4.1.4/demo-applications.zip) archive for all of the firmware files.

# Firmware Update Instructions

There are several ways to update the controller firmware. Choose the method most convenient for you.

## Z-Wave JS UI Update

You can use the controller OTW functionality of [Z-Wave JS UI](https://zwave-js.github.io/zwave-js-ui/) (version 8.8.2 or later).

1. Navigate to the ZUI control panel UI.
2. Select "ACTIONS" in the top right, then Select "ADVANCED ACTIONS"
3. Select the "UPDATE" button under "Firmware update OTW".
4. Read the warning messages.
5. Select "File" to open the file selector, and choose the firmware file you downloaded from a source above.
6. Select "UPDATE" to start the OTW update. Progress will be displayed in the message box on the top right of the UI.

## Home Assistant Z-Wave Integration Update

Not yet supported, but coming soon. Expect support hopefully by version 2023.3.

## Z-Wave JS Flash Utility Update

Z-Wave JS provides a flash command line utility, [@zwave-js/flash](https://www.npmjs.com/package/@zwave-js/flash). It requires Node.js and NPM:

```shell
npx -y @zwave-js/flash /dev/ttyUSB0 /path/to/fw/fw.gbl
```

Use the `--verbose` command line option to see detailed logging.

:warning: Be sure to stop any other Z-Wave JS applications prior to running the above. Otherwise, the update can fail and the controller will be hung at the bootloader.

## Docker Flash Update

The [`kpine/zwave-js-server`](https://github.com/kpine/zwave-js-server-docker/pkgs/container/zwave-js-server) Docker image includes the above Z-Wave JS flash utility:

```shell
docker run --rm -it \
  --device /dev/ttyUSB0:/dev/zwave \
  --volume /path/to/fw:/fw \
  ghcr.io/kpine/zwave-js-server:latest \
  flash /fw/fw.gbl
```

Use the `--verbose` command line option to see detailed logging.

:warning: Be sure to stop any other Z-Wave JS applications prior to running the above. Otherwise, the update can fail and the controller will be hung at the bootloader.
