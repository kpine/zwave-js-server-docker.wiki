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
  - [Zooz ZAC93 800 Long Range GPIO module](#zooz-zac93-800-long-range-gpio-module)
  - [Zooz ZST10 700 Z-Wave Stick](#zooz-zst10-700-z-wave-stick)
  - [Zooz ZST39 800 Long Range Z-Wave Stick](#zooz-zst39-800-long-range-z-wave-stick)
  - [Other Downloads](#other-downloads)
- [Firmware Update Instructions](#firmware-update-instructions)
  - [Z-Wave JS UI Update](#z-wave-js-ui-update)
  - [Home Assistant Z-Wave Integration Update](#home-assistant-z-wave-integration-update)
  - [Z-Wave JS Flash Utility Update](#z-wave-js-flash-utility-update)
  - [Container Flash Update](#container-flash-update)

# Disclaimer

:warning: While much effort has been made to provide accurate and up-to-date information and instructions, the information here may become out-of-date or contain mistakes. We provide this information on an "as-is" basis and make no warranty regarding any information provided on or through it, and disclaim liability for damages resulting from using it. See [License](https://github.com/kpine/zwave-js-server-docker/blob/main/LICENSE) for details.

# Firmware Downloads

There are multiple certified releases being maintained at this time. The latest of these are:

- **7.21.0** based on [Gecko SDK v4.4.0](https://github.com/SiliconLabs/gecko_sdk/releases/tag/v4.4.0) ([release notes](https://www.silabs.com/documents/public/release-notes/SRN14930-7.21.0.0.pdf))
- **7.20.2** based on [Gecko SDK v4.3.2](https://github.com/SiliconLabs/gecko_sdk/releases/tag/v4.3.2) ([release notes](https://www.silabs.com/documents/public/release-notes/SRN14930-7.20.2.0.pdf))
- **7.19.4** based on [Gecko SDK v4.2.4](https://github.com/SiliconLabs/gecko_sdk/releases/tag/v4.2.4) ([release notes](https://www.silabs.com/documents/public/release-notes/SRN14910-7.19.4.0.pdf))
- **7.18.8** based on [Gecko SDK v4.1.6](https://github.com/SiliconLabs/gecko_sdk/releases/tag/v4.1.6) ([release notes](https://www.silabs.com/documents/public/release-notes/SRN14889-7.18.8.0.pdf))

:rotating_light: Z-Wave JS has reported an issue to Silicon Labs for a possible 7.19 firmware bug, see [here](https://community.silabs.com/s/question/0D58Y0000ArDLnLSQW/sdk-719x-controller-locks-up-during-transmission-not-acknowledging-incoming-frames-missing-senddata-callback?language=en_US) for details. v7.18 or earlier is recommended at this time. This is *probably* issue 1227385 "The 700/800 controller can lock itself up. The controller is not able to send acknowledgements and the data transmitted is corrupted" added to the 7.21.0 release known issues.

:warning: Downgrading versions is usually not possible. For example, if you update to a 7.20 version you cannot later downgrade to 7.19 or 7.18, etc.

:warning: Not all vendors support the latest versions. Some vendors use the same firmware files included with the Gecko SDK, but this is not guaranteed. Do not assume that you can install a Gecko SDK firmware on your device. Contact your vendor's support before installing an unsupported version from a newer Gecko SDK, as there may be reasons why they haven't updated to the latest or they may be using their own custom firmware.

We recommend always using the vendor provided files and versions to reduce the risk of bricking your controller. Use other versions and files at your own risk. All downloads linked here go directly to their respective vendor websites.

Before flashing any firmware, verify the checksum of the downloaded file with the `md5sum` utility and compare with the values listed. If the values do not match, try downloading again or submit an issue if you believe there is a problem with the checksums listed.

Select a product:

<!-- no toc -->
- [Aeotec Z-Stick 7 or Z-Pi 7](#aeotec-z-stick-7-or-z-pi-7)
- [Everspring SA370](#everspring-sa370)
- [HomeSeer SmartStick+ G3](#homeseer-smartstick-g3)
- [Silicon Labs UZB-7 (SLUSB001A)](#silicon-labs-uzb-7-slusb001a)
- [Z-Wave.Me RaZberry 7](#z-waveme-razberry-7)
- [Zooz ZAC93 800 Long Range GPIO Module](#zooz-zac93-800-long-range-gpio-module)
- [Zooz ZST10 700 Z-Wave Stick](#zooz-zst10-700-z-wave-stick)
- [Zooz ZST39 800 Long Range Z-Wave Stick](#zooz-zst39-800-long-range-z-wave-stick)

For alternative download options, see [other downloads](#other-downloads).

Missing a product? Is a version out of date? Let us know by [submitting an issue](https://github.com/kpine/zwave-js-server-docker/issues/new).

## Aeotec Z-Stick 7 or Z-Pi 7

The Z-Stick 7 and Z-Pi 7 controllers are based on the EFR32ZG14 chipset.

:rotating_light: Aeotec previously supported v7.19.3 but as of 2023/10/04 has reverted their support documents to refer to firmware v7.17.2. Presumably this is because of the issue reported by Z-Wave JS in the v7.19 firmware. Visit their support site for downloads.

Official Aeotec update instructions:

- [Update Z-Stick 7 with Z-Wave JS UI](https://aeotec.freshdesk.com/support/solutions/articles/6000263744-update-z-stick-7-with-z-wavejs-ui)
- [Update Z-Stick 7 with Windows](https://aeotec.freshdesk.com/support/solutions/articles/6000252296-update-z-stick-7-with-windows)
- [Update Z-Stick 7 with Raspian OS / RPi](https://aeotec.freshdesk.com/support/solutions/articles/6000252997-update-z-stick-7-through-raspian-os)

## Everspring SA370

The Everspring SA370 controller uses a ZGM130S module. There are currently no official update instructions or downloads available.

This device may work with other ZGM130S based firmware files, but *use those files at your own risk!*

Known working versions:

- **7.17.2**
  - Download [ZW_SerialAPI_Controller_7_17_2_406_ZGM130S_REGION_US.gbl](https://github.com/SiliconLabs/gecko_sdk/raw/v4.0.2/protocol/z-wave/Apps/bin/gbl/ZW_SerialAPI_Controller_7_17_2_406_ZGM130S_REGION_US.gbl)
  - *MD5 checksum:* `6cc0961168d209221869bdfd64d5a138`

## HomeSeer SmartStick+ G3

The SmartStick+ G3 controller is based on the ZGM130S module.

⚠️ It seems HomeSeer has been doing maintenance on their support website, as the update instructions URL keep changing and any firmware download links are missing. As of now, the direct link below is still working.

Supported versions:

- **7.20.0**
  - Download [PCControllerForUpdatingZSTICKG3Firmware_7_20.zip](https://homeseer.com/updates4/PCControllerForUpdatingZSTICKG3Firmware_7_20.zip)
  - Unzip and install file `zwave_ncp_serial_api_controller_BRD4202A_7_20_0.gbl`
  - *MD5 checksum:* `7b1c9dd9d2aaa5f6a909d2a30a4e8381`

This download also includes the PC Controller software which can be used to install the firmware (Windows only).

Official HomeSeer update instructions and downloads:

- [Updating Z-Wave Firmware for SmartStick+ or Z-NET](https://docs.homeseer.com/products/updating-z-wave-firmware-for-smartstick-or-z-net)


## Silicon Labs UZB-7 (SLUSB001A)

The UZB-7 controller is based on the EFR32ZG14 chipset.

As this is a developer reference board with no official support, the latest GA versions of firmware are listed. New versions may introduce new bugs, so take care if you are using this in a production system. Consider waiting until the firmware is vetted by others.

The firmware file to install depends on your requirements:

- BRD4201A: +14dBm, with SAW filters
- BRD4206A: +14dBm, Z-Wave Long Range (US only)

:rotating_light: Some users have reported problems with versions 7.19, 7.20 and 7.21 for the the **BRD4206A** variant. These versions can result in severely reduced RF range. The 7.19/7.20 BRD4201A variant works OK, however you lose Long Range capabilities. The 7.21 BRD4201A variant does not work. See [1](https://github.com/zwave-js/node-zwave-js/discussions/6161), [2](https://github.com/zwave-js/node-zwave-js/discussions/2544#discussioncomment-4884988) and [3](https://community.silabs.com/s/question/0D58Y0000ATI2q8SQD/upgraded-firmware-completely-lost-all-range?language=en_US) for details.

Latest and stable releases:

- BRD4201A
  - **7.21.0** (latest)
    - Direct downloads from GitHub are not working at this time. Download [demo-applications.zip](https://github.com/SiliconLabs/gecko_sdk/releases/download/v4.4.0/demo-applications.zip) and extract the `zwave_ncp_serial_api_controller_BRD4201A.gbl` file manually.
    - *MD5 checksum:* `e22c060234ff4c9e5c40fcc0d9eea53b`
  - **7.18.8** (stable)
    - Download [zwave_ncp_serial_api_controller_BRD4201A.gbl](https://github.com/SiliconLabs/gecko_sdk/raw/v4.1.6/protocol/z-wave/Apps/bin/gbl/zwave_ncp_serial_api_controller_BRD4201A.gbl)
    - *MD5 checksum:* `38df5ac73299169c957f257f2d8c3cff`
- BRD4206A
  - **7.21.0** (latest)
    - Direct downloads from GitHub are not working at this time. Download [demo-applications.zip](https://github.com/SiliconLabs/gecko_sdk/releases/download/v4.4.0/demo-applications.zip) and extract the `zwave_ncp_serial_api_controller_BRD4206A.gbl` file manually.
    - *MD5 checksum:* `b36b3f9a02272fe0055df2da5ab5bcda`
  - **7.18.8** (stable)
    - Download [zwave_ncp_serial_api_controller_BRD4206A.gbl](https://github.com/SiliconLabs/gecko_sdk/raw/v4.1.6/protocol/z-wave/Apps/bin/gbl/zwave_ncp_serial_api_controller_BRD4206A.gbl)
    - *MD5 checksum:* `496924733c76a82eadef0ca4a848ea54`

Official Silicon Labs update instructions:

- [Z-Wave 700/800: OTW of Controller](https://community.silabs.com/s/article/z-wave-700-otw-of-controller)
- [Z-Wave 700: Programming UZB7 Controller Stick](https://community.silabs.com/s/article/z-wave-700-programming-uzb7-controller-stick)

## Z-Wave.Me RaZberry 7

:warning: The RaZberry 7 controllers use custom firmware. Do not follow this guide or use any of the referenced firmware files. Visit [UZB/RaZberry Firmwares](https://z-wave.me/support/uzbrazberry-firmwares/) for firmware and support.

## Zooz ZAC93 800 Long Range GPIO module

The Zooz ZST39 800 Long Range GPIO module is an 800-series controller based on the EFR32ZG23A chipset.

This device uses a custom firmware, so you should not use any of the generic Silicon Labs firmware. Use only Zooz firmware.

Supported versions:

- **1.20** (based on SDK **7.19.3**)
  - Download [ZAC93_SDK_7.19.3_US-LR_V01R20.zip](https://www.getzooz.com/firmware/ZAC93_SDK_7.19.3_US-LR_V01R20.zip)
  - Unzip and install file `ZAC93_SDK_7.19.3_US-LR_V01R20.gbl`
  - *MD5 checksum:* `32df1202b4a600946dc21c06f87cc4dc`
- **1.10** (based on SDK **7.18.3**) :star: recommended
  - Download [ZAC93_SDK_7.18.3_US-LR_V01R10.zip](https://www.getzooz.com/firmware/ZAC93_SDK_7.18.3_US-LR_V01R10.zip)
  - Unzip and install file `ZAC93_SDK_7.18.3_US-LR_V01R10.gbl`
  - *MD5 checksum:* `2fea2b4800d1f335ac5ea10ced6644cf`

Official Zooz update instructions and downloads:

- [How to Perform an OTW Firmware Update on Your ZST39 800 Long Range Z-Wave Stick ](https://www.support.getzooz.com/kb/article/1276-how-to-perform-an-otw-firmware-update-on-your-zst39-800-long-range-z-wave-stick/)
- [Zooz OTA Firmware Files](https://www.support.getzooz.com/kb/article/1158-zooz-ota-firmware-files/)

## Zooz ZST10 700 Z-Wave Stick

The Zooz ZST10 700 Z-Wave Stick controller is based on the ZGM130S module.

Supported versions:

- **7.18.3**
  - Download [ZST10_700_7_18_3_US.zip](https://www.getzooz.com/firmware/ZST10_700_7_18_3_US.zip)
  - Unzip and install file `Zooz_ZST10-700_SDK_7.18.3_US.gbl`
  - *MD5 checksum:* `0518a72f97eef268820fe41299d1b118`

Official Zooz update instructions and downloads:

- [How to Perform an OTA Firmware Update on Your ZST10 700 Z-Wave Stick](https://www.support.getzooz.com/kb/article/931-how-to-perform-an-ota-firmware-update-on-your-zst10-700-z-wave-stick/#)
- [Zooz OTA Firmware Files](https://www.support.getzooz.com/kb/article/1158-zooz-ota-firmware-files/)

## Zooz ZST39 800 Long Range Z-Wave Stick

The Zooz ZST39 800 Long Range Z-Wave Stick is an 800-series controller based on the EFR32ZG23A chipset.

This device uses a custom firmware, so you should not use any of the generic Silicon Labs firmware. Use only Zooz firmware.

Supported versions:

- **1.20** (based on SDK **7.19.3**)
  - Download [ZST39_SDK_7.19.3_US-LR_V01R20.zip](https://www.getzooz.com/firmware/ZST39_SDK_7.19.3_US-LR_V01R20.zip)
  - Unzip and install file `ZST39_SDK_7.19.3_US-LR_V01R20.gbl`
  - *MD5 checksum:* `a951c09411dd48080c2770788ac17613`
- **1.10** (based on SDK **7.18.3**) :star: recommended
  - Download [ZST39_SDK_7.18.3_US-LR_V01R10.zip](https://www.getzooz.com/firmware/ZST39_SDK_7.18.3_US-LR_V01R10.zip)
  - Unzip and install file `ZST39_SDK_7.18.3_US-LR_V01R10.gbl`
  - *MD5 checksum:* `ba939aeab89736e082e7e069b462bcf4`

Official Zooz update instructions and downloads:

- [Zooz OTA Firmware Files](https://www.support.getzooz.com/kb/article/1158-zooz-ota-firmware-files/)

## Other Downloads

Download the v4.4.0 [demo-applications.zip](https://github.com/SiliconLabs/gecko_sdk/releases/download/v4.4.0/demo-applications.zip) archive for all of the firmware files.

# Firmware Update Instructions

There are several ways to update the controller firmware. Choose the most convenient method.

## Z-Wave JS UI Update

You can use the controller OTW functionality of [Z-Wave JS UI](https://zwave-js.github.io/zwave-js-ui/) (version 8.8.2 or later).

1. Navigate to the ZUI control panel UI.
2. Select the blue FAB (floating action button), which is a floating round plus sign at the bottom of the screen.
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

Z-Wave JS provides a flash command line utility, [@zwave-js/flash](https://www.npmjs.com/package/@zwave-js/flash). It requires Node.js and npm:

```shell
npx -y @zwave-js/flash /dev/ttyUSB0 /path/to/fw/fw.gbl
```

Use the `--verbose` command line option to see detailed logging.

:warning: Be sure to stop any other Z-Wave JS applications prior to running the above. Otherwise, the update can fail and the controller will be hung at the bootloader.

## Container Flash Update

The [`kpine/zwave-js-server`](https://github.com/kpine/zwave-js-server-docker/pkgs/container/zwave-js-server) container image includes the above Z-Wave JS flash utility:

```shell
docker run --rm -it \
  --device /dev/ttyUSB0:/dev/zwave \
  --volume /path/to/fw:/fw \
  ghcr.io/kpine/zwave-js-server:latest \
  flash /fw/fw.gbl
```

Use the `--verbose` command line option to see detailed logging.

:warning: Be sure to stop any other Z-Wave JS applications prior to running the above. Otherwise, the update can fail and the controller will be hung at the bootloader.
