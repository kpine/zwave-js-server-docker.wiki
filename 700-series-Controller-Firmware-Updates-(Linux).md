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

:warning: While much effort has been made to provide accurate and up-to-date information and instructions, the information here may become out-of-date or contain mistakes. We provide this information on an "as-is" basis and make no warranty regarding any information provided on or through it, and disclaim liability for damages resulting from using it. See [License](https://github.com/kpine/zwave-js-server-docker/blob/main/LICENSE) for details.

# Firmware Downloads

There are multiple certified releases being maintained at this time. The latest of these are:

- **7.20.1** based on [Gecko SDK v4.3.1](https://github.com/SiliconLabs/gecko_sdk/releases/tag/v4.3.1)
- **7.19.4** based on [Gecko SDK v4.2.4](https://github.com/SiliconLabs/gecko_sdk/releases/tag/v4.2.4)
- **7.18.6** based on [Gecko SDK v4.1.5](https://github.com/SiliconLabs/gecko_sdk/releases/tag/v4.1.5)

:warning: Downgrading versions is not possible. For example, if you update to a 7.20 version you cannot later downgrade to 7.19 or 7.18, etc.

:warning: Not all vendors support the latest versions. Some vendors use the same firmware files included with the Gecko SDK, but this is not guaranteed. Do not assume that you can install a Gecko SDK firmware on your device. Contact your vendor's support before installing an unsupported version from a newer Gecko SDK, as there may be reasons why they haven't updated to the latest or they may be using their own custom firmware.

We recommend always using the vendor provided files and versions to reduce the risk of bricking your controller. Use other versions and files at your own risk.

Before flashing any firmware, verify the checksum of the downloaded file with the `md5sum` utility and compare with the values listed. If the values do not match, try downloading again or submit an issue if you believe there is a problem with the checksums listed.

Select a product:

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

The Z-Stick 7 and Z-Pi 7 controllers are based on the EFR32ZG14 chipset.

Official Aeotec update instructions:

- [Update Z-Stick 7 with Z-Wave JS UI](https://aeotec.freshdesk.com/support/solutions/articles/6000263744-update-z-stick-7-with-z-wavejs-ui)
- [Update Z-Stick 7 with Windows](https://aeotec.freshdesk.com/support/solutions/articles/6000252296-update-z-stick-7-with-windows)
- [Update Z-Stick 7 with Raspian OS / RPi](https://aeotec.freshdesk.com/support/solutions/articles/6000252997-update-z-stick-7-through-raspian-os)

Supported version: **7.19.2**

- [Download](https://aeotec.freshdesk.com/helpdesk/attachments/6174117156) - *MD5 checksum*: `c1debfb4682b6ee48dbb0573bc0e189a`

## Everspring SA370

The Everspring SA370 controller uses a ZGM130S module. There are currently no official update instructions or downloads available.

Known working version: **7.17.2**

- [Download](https://github.com/SiliconLabs/gecko_sdk/raw/v4.0.2/protocol/z-wave/Apps/bin/gbl/ZW_SerialAPI_Controller_7_17_2_406_ZGM130S_REGION_US.gbl) - *MD5 checksum:* `6cc0961168d209221869bdfd64d5a138`

This device may use the same files as the HomeSeer SmartStick+ G3 and Zooz ZST10 700 since it shares the same Z-Wave module. *Use those files at your own risk!*

## HomeSeer SmartStick+ G3

The SmartStick+ G3 controller is based on the ZGM130S module.

See [Updating Z-Wave Firmware for SmartStick+ or Z-NET](https://docs.homeseer.com/products/interfaces/smartstick+/updating-z-wave-firmware-for-smartstick+-or-z-net) for the official HomeSeer update instructions. The latest versions are always available at [Firmware Downloads](https://homeseer.com/current-downloads/).

Supported version: **7.18.2**

- [Download](https://homeseer.com/updates4/zwave_ncp_serial_api_controller_BRD4202A_7_18_2.gbl) - *MD5 checksum:* `a39fe3dbe638e1d021c2049d9f450e4a`

A bundle containing the latest firmware file and the PC Controller software is also available for [download](https://homeseer.com/updates4/PC-Controller-SmartStick-G3.zip). This is an easy alternative if a Windows PC is available.

## Silicon Labs UZB-7 (SLUSB001A)

The UZB-7 controller is based on the EFR32ZG14 chipset.

See [Z-Wave 700/800: OTW of Controller](https://community.silabs.com/s/article/z-wave-700-otw-of-controller) or [Z-Wave 700: Programming UZB7 Controller Stick](https://community.silabs.com/s/article/z-wave-700-programming-uzb7-controller-stick) for official Silicon Labs update instructions. As this is a developer reference board with no official support, the latest GA version of firmware is always listed. New versions of firmware may introduce new bugs, so take care if you are using this in a production system, and consider waiting until the firmware is vetted by others.

The firmware file to install depends on your requirements:

- BRD4201A: +14dBm, with SAW filters
- BRD4206A: +14dBm, Z-Wave Long Range

🚨 🚨 **v7.18.6** is the recommended version for the **BRD4206A** variant. Versions 7.19 and 7.20 are broken for some users and can result in severely reduced RF range, even for US region. The 7.19/7.20 BRD4201A variant works OK, however you lose Long Range capabilities. See [1](https://github.com/zwave-js/node-zwave-js/discussions/6161), [2](https://github.com/zwave-js/node-zwave-js/discussions/2544#discussioncomment-4884988) and [3](https://community.silabs.com/s/question/0D58Y0000ATI2q8SQD/upgraded-firmware-completely-lost-all-range?language=en_US) for details.

Latest versions:

- **7.18.6** (Recommended for BRD4206A)
  - [Download](https://github.com/SiliconLabs/gecko_sdk/raw/v4.1.5/protocol/z-wave/Apps/bin/gbl/zwave_ncp_serial_api_controller_BRD4201A.gbl) BRD4201A - *MD5 checksum:* `677e8fc31e84a538541899e6cf0cbaa5`
  - [Download](https://github.com/SiliconLabs/gecko_sdk/raw/v4.1.5/protocol/z-wave/Apps/bin/gbl/zwave_ncp_serial_api_controller_BRD4206A.gbl) BRD4206A - *MD5 checksum:* `0e0a6606e9bb01339e256293dc3130a1`
- **7.19.4**
  - [Download](https://github.com/SiliconLabs/gecko_sdk/raw/v4.2.4/protocol/z-wave/Apps/bin/gbl/zwave_ncp_serial_api_controller_BRD4201A.gbl) BRD4201A - *MD5 checksum:* `683613f3aae74496eb7a997a4ed40c26`
  - [Download](https://github.com/SiliconLabs/gecko_sdk/raw/v4.2.4/protocol/z-wave/Apps/bin/gbl/zwave_ncp_serial_api_controller_BRD4206A.gbl) BRD4206A - *MD5 checksum:* `5370776f2984bb5c104a13d70c7351eb`
- **7.20.1**
  - [Download](https://github.com/SiliconLabs/gecko_sdk/raw/v4.3.1/protocol/z-wave/Apps/bin/gbl/zwave_ncp_serial_api_controller_BRD4201A.gbl) BRD4201A - *MD5 checksum:* `0bd996e1540dc3fd8ddcc183a45e1bf6`
  - [Download](https://github.com/SiliconLabs/gecko_sdk/raw/v4.3.1/protocol/z-wave/Apps/bin/gbl/zwave_ncp_serial_api_controller_BRD4206A.gbl) BRD4206A - *MD5 checksum:* `972b02dbb8232cff2f499d52e9e27a2e`

## Z-Wave.Me RaZberry 7

:warning: The RaZberry 7 controllers use custom firmware. Do not follow this guide or use any of the referenced firmware files. Visit [UZB/RaZberry Firmwares](https://z-wave.me/support/uzbrazberry-firmwares/) for firmware and support.

## Zooz ZST10 700 Z-Wave Stick

The Zooz ZST10 700 Z-Wave Stick controller is  is based on the ZGM130S module.

See [How to Perform an OTA Firmware Update on Your ZST10 700 Z-Wave Stick](https://www.support.getzooz.com/kb/article/931-how-to-perform-an-ota-firmware-update-on-your-zst10-700-z-wave-stick/#) for the official Zooz update instructions.

Supported version: **7.18.3**

- [Download](https://www.getzooz.com/firmware/ZST10_700_7_18_3_US.zip) - *MD5 checksum:* `0518a72f97eef268820fe41299d1b118`

Don't forget to unzip the download, which contains the actual `gbl` file.

## Zooz ZST39 800 Long Range Z-Wave Stick

The Zooz ZST39 800 Long Range Z-Wave Stick is an 800-series controller based on the EFR32ZG23A chipset.

This device uses a custom firmware, so you should not use any of the generic Silicon Labs firmware.

The firmware file is not posted publicly. You must sign up for a [support account](https://www.support.getzooz.com/?login=1) and register your device. Once approved, you will have access to the [Zooz OTA Firmware Files](https://www.support.getzooz.com/kb/article/1158-zooz-ota-firmware-files/) page where the firmware can be downloaded.

Supported version: **1.04 (SDK 7.18.3)**

- [Download](https://www.support.getzooz.com/kb/article/1158-zooz-ota-firmware-files/) - *MD5 checksum:* `239008bb7111b323b29dcedbdcde372c`

## Other Downloads

### Zip Archive Download

Download the [demo-applications.zip](https://github.com/SiliconLabs/gecko_sdk/releases/download/v4.2.4/demo-applications.zip) archive for all of the firmware files.

# Firmware Update Instructions

There are several ways to update the controller firmware. Choose the method most convenient for you.

## Z-Wave JS UI Update

You can use the controller OTW functionality of [Z-Wave JS UI](https://zwave-js.github.io/zwave-js-ui/) (version 8.8.2 or later).

1. Navigate to the ZUI control panel UI.
2. Select the blue FAB (floating action button), which is a floating round plus sign at the buttom of the screen.
3. Select the "Advanced Actions" button, which looks like a magic wand.
4. Select "Update" under "Firmware update OTW"
5. Read the warning message.
6. Select "File" to open the file selector, and choose the firmware file you downloaded from a source above.
7. Select "UPDATE" to start the OTW update. Progress will be displayed in the message box on the top right of the UI.

## Home Assistant Z-Wave Integration Update

You can use the device update functionality provided by the [Z-Wave integration](https://www.home-assistant.io/integrations/zwave_js/) in Home Assistant (version 2023.3 or later).

1. Navigate to Settings -> Devices & Services -> Devices
2. Select your Z-Wave controller Device
3. Select "UPDATE" in the Device info panel.
4. Select "YES" if you agree to the warning prompt.
5. Select the "Upload Firmware" field to open the file selector, and choose the firmware file you downloaded from a source above.
6. Select "BEGIN FIRMWARE UPDATE" to start the OTW update. Progress will be displayed in the dialog.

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
