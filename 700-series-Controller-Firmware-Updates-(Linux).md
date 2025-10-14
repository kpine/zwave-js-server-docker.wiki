<!-- omit from toc -->
# Overview

This guide describes where to download Over-The-Wire (OTW) firmware upgrade files for Z-Wave 700 and 800-series controllers, and how to flash the controllers using freely available tools.

If using unofficial tools does not appeal to you, stop now and follow your vendor's official instructions, or contact them directly for support. See [Disclaimer](#disclaimer).

<!-- omit from toc -->
## Table of Contents

- [Disclaimer](#disclaimer)
- [SDK and Firmware Downloads](#sdk-and-firmware-downloads)
- [Firmware Update Instructions](#firmware-update-instructions)

# Disclaimer

> [!WARNING]
> While much effort has been made to provide accurate and up-to-date information and instructions, the information here may become out-of-date or contain mistakes. We provide this information on an "as-is" basis and make no warranty regarding any information provided on or through it, and disclaim liability for damages resulting from using it. See [License](https://github.com/kpine/zwave-js-server-docker/blob/main/LICENSE) for details.

# SDK and Firmware Downloads

There are multiple certified releases being maintained at this time. The latest of these are:

- **7.24.4** based on [Simplicity SDK 2025.6.2](https://github.com/SiliconLabs/simplicity_sdk/releases/tag/v2025.6.2) ([release notes](https://docs.silabs.com/sisdk-release-notes/2025.6.2/sisdk-zwave-release-notes/)) - 800-series only
- **7.21.7** based on [Gecko SDK v4.5.0](https://github.com/SiliconLabs/gecko_sdk/releases/tag/v4.5.0) ([release notes](https://www.silabs.com/documents/public/release-notes/SRN14930-7.21.7.0.pdf)) - 700-series only
- **7.18.8** based on [Gecko SDK v4.1.6](https://github.com/SiliconLabs/gecko_sdk/releases/tag/v4.1.6) ([release notes](https://www.silabs.com/documents/public/release-notes/SRN14889-7.18.8.0.pdf)) - 700-series only

> [!TIP]
> Before upgrading your controller, make an NVM backup using [Z-Wave JS UI](https://zwave-js.github.io/zwave-js-ui/#/). In case of a catastrophic failure (controller brick) you will be able to restore the NVM and entire Z-Wave network onto a new replacement controller.

> [!NOTE]
> As of v7.22.0, the Gecko SDK has been replaced by the Simplicity SDK and support for 700-series controllers has been dropped, with 7.21.x being the last release.

> [!CAUTION]
> Z-Wave JS has reported an issue to Silicon Labs for a controller firmware bug. It is recommended to stay on v7.18 or earlier, or upgrade to 7.22.1 or later for 800-series, and 7.21.7 or later for 700-series. See:
>
> - [SDK 7.19.x: Controller locks up during transmission, not acknowledging incoming frames, missing SendData callback](https://community.silabs.com/s/question/0D58Y0000ArDLnLSQW/sdk-719x-controller-locks-up-during-transmission-not-acknowledging-incoming-frames-missing-senddata-callback?language=en_US)
> - [Controller reports being jammed during usage and provokes the Zwave network to stall for several seconds](https://community.silabs.com/s/question/0D5Vm0000036y3PKAQ/controller-reports-being-jammed-during-usage-and-provokes-the-zwave-network-to-stall-for-several-seconds?language=en_US)

> [!WARNING]
> Downgrading versions is usually not possible as it is blocked by the Gecko bootloader. For example, if you update to a 7.20 version you cannot later downgrade to 7.19 or 7.18, etc. Error `0x18` is usually an indicator of this. In some cases the bootloader may be unlocked and allow the downgrade.

> [!IMPORTANT]
> Not all vendors support the latest versions. Some vendors use the same firmware files included with the Simplicity / Gecko SDK, but this is not guaranteed. Do not assume that you can install a Simplicity / Gecko SDK firmware on your device. Contact your vendor's support before installing an unsupported version from a newer SDK, as there may be reasons why they haven't updated to the latest or they may be using their own custom firmware.

We recommend always using the vendor provided files and versions to reduce the risk of bricking your controller. Use other versions and files at your own risk. All downloads linked here go directly to their respective vendor websites.

## Choose your device

<!-- no toc -->
- [Aeotec Z-Pi 7 (ZWA025)](#aeotec-z-stick--z-pi)
- [Aeotec Z-Stick 7 (ZWA010)](#aeotec-z-stick--z-pi)
- [Aeotec Z-Stick 10 Pro (ZWA060)](#aeotec-z-stick--z-pi)
- [Everspring SA370](#everspring-sa370)
- [Home Assistant Connect ZWA-2](#home-assistant-connect-zwa-2)
- [HomeSeer SmartStick G8](#homeseer-smartstick)
- [HomeSeer SmartStick+ G3](#homeseer-smartstick)
- [HomeSeer Z-NET G3](#homeseer-z-net)
- [Silicon Labs UZB-7 (SLUSB001A / SLUSB7000A)](#silicon-labs-uzb-7-slusb001a--slusb7000a)
- [Silicon Labs EFR32xG28 Explorer Kit (xG28-EK2705A)](#silicon-labs-z-wave-800-series-kits)
- [Silicon Labs Z-Wave 800 Series Development Kit (ZGM230-DK2603A)](#silicon-labs-z-wave-800-series-kits)
- [Wise Connect Z-Wave 800 & ZigBee 3 PoE Network Unit](#wise-connect-usb--gpio--poe)
- [Wise Connect Z-Wave 800 & ZigBee 3 PoE Unit for Pi5](#wise-connect-usb--gpio--poe)
- [Wise Connect Z-Wave 800 & ZigBee 3 PoE Unit for Pi4b](#wise-connect-usb--gpio--poe)
- [Wise Connect Pi4 Pi5 PoE Hat](#wise-connect-usb--gpio--poe)
- [Wise Connect Z-Wave 800 LR 1.5 mile USB Dongle](#wise-connect-usb--gpio--poe)
- [Wise Connect Z-Wave 800 & ZigBee 3 GPIO Unit](#wise-connect-usb--gpio--poe)
- [Z-Wave.Me Multi-Protocol Controller](#z-waveme)
- [Z-Wave.Me RaZberry 7 (ZME_RAZBERRY7)](#z-waveme)
- [Z-Wave.Me RaZberry 7 Pro 868 MHz (ZMEERAZBERRY7_PRO)](#z-waveme)
- [Z-Wave.Me RaZberry 7 Pro 908-921 MHz (ZMEURAZBERRY7_PRO)](#z-waveme)
- [Z-Wave.Me Z-Station 868 MHz (ZMEEZSTATION_ZW_ZB)](#z-waveme)
- [Z-Wave.Me Z-Station 908-921 MHz (ZMEUZSTATION_ZW_ZB)](#z-waveme)
- [Z-Wave.Me Z-Station (No antennas) (ZME_ZSTATION_ZW_ZB)](#z-waveme)
- [Z-Wave.Me mPCIe adaptor](#z-waveme)
- [Zooz ZAC93 800 Long Range GPIO Module](#zooz-z-wave-800-stick--gpio-modules)
- [Zooz ZST10 700 Z-Wave Stick](#zooz-zst10-700-z-wave-stick)
- [Zooz ZST39 800 Long Range Z-Wave Stick](#zooz-z-wave-800-stick--gpio-modules)

For alternative download options, see [other downloads](#other-downloads).

Missing a product? Let us know by [starting a discussion](https://github.com/kpine/zwave-js-server-docker/discussions).

## Aeotec Z-Stick / Z-Pi

The *Z-Stick 7* and *Z-Pi 7* are 700-series controllers based on the EFR32ZG14 chipset.

The *Z-Stick 10 Pro* is an 800-series controller based on the EFR32ZG23 chipset.

Refer to official Aeotec update instructions:

- [Update Z-Stick 7 with Z-WaveJS UI](https://aeotec.freshdesk.com/support/solutions/articles/6000263744-update-z-stick-7-with-z-wavejs-ui)
- [Update Z-Stick 7 with Windows](https://aeotec.freshdesk.com/support/solutions/articles/6000252296-update-z-stick-7-with-windows-v7-18-8-v7-21-5-)
- [Update Z-Pi 7 with ZWaveJS UI](https://aeotec.freshdesk.com/support/solutions/articles/6000263745-update-z-pi-7-with-zwavejs-ui-v7-18-2-v7-21-5-)
- [Update Z-Pi 7 with Raspbian OS / RPi](https://aeotec.freshdesk.com/support/solutions/articles/6000252820-update-z-pi-7-with-raspbian-os-rpi-v7-18-8-)
- [How to downgrade Z-Stick 7 with ZWaveJS UI](https://aeotec.freshdesk.com/support/solutions/articles/6000269364-how-to-downgrade-z-stick-7-with-zwavejs-ui)

## Everspring SA370

The *SA370* is a 700-series controller based on the ZGM130S module. There are currently no official update instructions or downloads available.

Known working versions:

- **7.17.2**
  - Download [ZW_SerialAPI_Controller_7_17_2_406_ZGM130S_REGION_US.gbl](https://github.com/SiliconLabs/gecko_sdk/raw/v4.0.2/protocol/z-wave/Apps/bin/gbl/ZW_SerialAPI_Controller_7_17_2_406_ZGM130S_REGION_US.gbl)
  - *MD5 checksum:* `6cc0961168d209221869bdfd64d5a138`

## Home Assistant Connect ZWA-2

The *ZWA-2* is an 800-series controller. The ZWA-2 firmware is opensource and can be downloaded from https://github.com/NabuCasa/zwave-firmware/releases.

If you use Home Assistant or Z-Wave JS UI, both applications support automatic firmware updates and no manual download is required. See [Updating the Home Assistant Connect ZWA-2 firmware](https://support.nabucasa.com/hc/en-us/articles/28689762313373-Updating-the-Home-Assistant-Connect-ZWA-2-firmware) for Home Assistant instructions.

The [Home Assistant Connect ZWA-2 Toolbox](https://home-assistant.github.io/zwa2-toolbox/) web application can also be used to update the firmware of a locally connected controller. This website only works with Google Chrome.

Refer to the official [support documentation]([Home Assistant Connect ZWA-2](https://support.nabucasa.com/hc/en-us/categories/28669861145885)) for additional information.

## HomeSeer SmartStick

- *SmartStick G8* is an 800-series controller
- *SmartStick+ G3* is a 700-series controller based on the ZGM130S module

Refer to the official HomeSeer update instructions:

- [SmartStick Firmware Updates](https://docs.homeseer.com/products/smartstick-firmware-updates)

## HomeSeer Z-Net

The *Z-NET G3* is a 700-series controller.

Refer to the official HomeSeer update instructions:

- [Z-NET G3 Firmware Updates](https://docs.homeseer.com/products/z-net-g3-firmware-updates)

## Silicon Labs UZB-7 (SLUSB001A / SLUSB7000A)

The *UZB-7* controller is based on the EFR32ZG14 chipset.

As this is a developer reference board with no official support, the latest GA versions of firmware are listed. New versions may introduce new bugs, so take care if you are using this in a production system. Consider waiting until the firmware is vetted by others.

The firmware file to install depends on your requirements:

- BRD4201A: +14dBm, with SAW filters
- BRD4206A: +14dBm, Z-Wave Long Range (US only)

> [!WARNING]
> Some users have reported problems with versions 7.19, 7.20 and 7.21 for the the **BRD4206A** variant. These versions can result in severely reduced RF range. The BRD4201A variant works fine (and in my testing Long Range still works). See [1](https://github.com/zwave-js/node-zwave-js/discussions/6161), [2](https://github.com/zwave-js/node-zwave-js/discussions/2544#discussioncomment-4884988) and [3](https://community.silabs.com/s/question/0D58Y0000ATI2q8SQD/upgraded-firmware-completely-lost-all-range?language=en_US) for details.

> [!CAUTION]
> Always upgrade to v7.18.8 before going to v7.21 or later. Upgrading directly to v7.21 with versions before v7.18.8 may either fail or brick the controller. Always upgrade to v7.18.8 first, then v7.21. See [700-Series Firmware Compatibility](#700-series-firmware-compatibility) for details.

Latest and stable releases:

- BRD4201A
  - **7.21.7** (latest)
    - There is no direct download. Download [demo-applications.zip](https://github.com/SiliconLabs/gecko_sdk/releases/download/v4.5.0/demo-applications.zip) and extract the `zwave_ncp_serial_api_controller_BRD4201A.gbl` file manually.
    - *MD5 checksum:* `4197dba3cd1062ae0cc994fd25f0de1a`
  - **7.18.8** (stable)
    - Download [zwave_ncp_serial_api_controller_BRD4201A.gbl](https://github.com/SiliconLabs/gecko_sdk/raw/v4.1.6/protocol/z-wave/Apps/bin/gbl/zwave_ncp_serial_api_controller_BRD4201A.gbl)
    - *MD5 checksum:* `38df5ac73299169c957f257f2d8c3cff`
- BRD4206A
  - **7.21.7** (latest)
    - There is no direct download. Download [demo-applications.zip](https://github.com/SiliconLabs/gecko_sdk/releases/download/v4.5.0/demo-applications.zip) and extract the `zwave_ncp_serial_api_controller_BRD4206A.gbl` file manually.
    - *MD5 checksum:* `51acb360a70cfdda08a5168efde9f5a5`
  - **7.18.8** (stable)
    - Download [zwave_ncp_serial_api_controller_BRD4206A.gbl](https://github.com/SiliconLabs/gecko_sdk/raw/v4.1.6/protocol/z-wave/Apps/bin/gbl/zwave_ncp_serial_api_controller_BRD4206A.gbl)
    - *MD5 checksum:* `496924733c76a82eadef0ca4a848ea54`

Here are some shell commands (Linux, etc.) to download and extract the files from the `demo-applications.zip` file:

```console
# Download
wget https://github.com/SiliconLabs/gecko_sdk/releases/download/v4.5.0/demo-applications.zip

# unzip
unzip -o -j demo-applications.zip protocol/z-wave/Apps/bin/gbl/zwave_ncp_serial_api_controller_BRD4201A.gbl
unzip -o -j demo-applications.zip protocol/z-wave/Apps/bin/gbl/zwave_ncp_serial_api_controller_BRD4206A.gbl

# 7z
7z -y e demo-applications.zip protocol/z-wave/Apps/bin/gbl/zwave_ncp_serial_api_controller_BRD4201A.gbl
7z -y e demo-applications.zip protocol/z-wave/Apps/bin/gbl/zwave_ncp_serial_api_controller_BRD4206A.gbl

# Verify checksum
md5sum zwave_ncp_serial_api_controller_*.gbl
```

Official Silicon Labs update instructions:

- [Z-Wave 700/800: OTW of Controller](https://community.silabs.com/s/article/z-wave-700-otw-of-controller)
- [Z-Wave 700: Programming UZB7 Controller Stick](https://community.silabs.com/s/article/z-wave-700-programming-uzb7-controller-stick)

## Silicon Labs Z-Wave 800 Series Kits

- [*800 Series Dev Kit (ZGM230-DK2603A)*](https://www.silabs.com/development-tools/wireless/z-wave/z-wave-800-dev-kit?tab=overview) is based on the ZGM230S SiP module and utilizes the BRD2603A radio board. It is a multifunction device that can be used as either a controller are an end device depending on how it's programmed.
- [*EFR32xG29 Explorer Kit (xG28-EK2705A)*](https://www.silabs.com/development-tools/wireless/efr32xg28-explorer-kit?tab=overview) is based on the EFR32ZG28B312F1024IM48 SOC and utilizes the BRD2705A radio board.  It is a multifunction device that can be used as either a controller are an end device depending on how it's programmed.

The preferred way to update the firmware on either of the above devices is with Simplicity Studio.

## Wise Connect USB / GPIO / POE

Wise Connect make a number of 800-series Z-Wave controllers with USB, GPIO and POE formats. These use a proprietary firmware. Refer to the official Wise Connect downloads and update instructions:

- [Downloads](https://www.thewiseconn.com/support/#downloads)
- [Instructions](https://www.thewiseconn.com/support/#instructions)

## Z-Wave.Me

The Z-Wave.ME controllers use a proprietary firmware. The [Z-Way](https://z-wave.me/z-way/) software is the easiest and safest way to update.

Refer to the official Z-Wave.Me update instructions and downloads:

- [UZB/RaZberry Firmwares](https://z-wave.me/support/uzbrazberry-firmwares/)
- [UZB/RazBerry Versions Graph](https://service.z-wave.me/expertui/uzb-stats/versions-graph.html?) (sometimes this lists newer versions than the previous page)

## Zooz ZST10 700 Z-Wave Stick

The Zooz ZST10 700 Z-Wave Stick controller is a BRD4202A radio board (ZGM130S module). This controller is discontinued and receives no further updates. The last SDK version provided by Zooz is v7.18.3. This is sufficient for most users.

Refer to the official Zooz update instructions and downloads:

- [Zooz OTA Firmware Files](https://www.support.getzooz.com/kb/article/1158-zooz-ota-firmware-files/)
- [How to Perform an OTW Firmware Update on Your ZST10 700 Z-Wave Stick ](https://www.support.getzooz.com/kb/article/931-how-to-perform-an-ota-firmware-update-on-your-zst10-700-z-wave-stick/)
- [ZST10 700 Z-Wave Stick Change Log ](https://www.support.getzooz.com/kb/article/1351-zst10-700-z-wave-stick-change-log/)

There may be multiple revisions of the ZST10. The oldest ones use the official Silicon Labs Gecko SDK for the BRD4202A radio board, which means they can be upgraded using the firmware files from the Gecko SDK. These revisions identify as "Silicon Labs CP210x UART Bridge" USB devices.

```console
$ lsusb -d 10c4:
Bus 001 Device 003: ID 10c4:ea60 Silicon Labs CP210x UART Bridge
```

If your ZST10 700 identifies as a Zooz, it is not upgradable past v7.18.3.

> [!CAUTION]
> Always upgrade to v7.18.8 before going to v7.21 or later. Upgrading directly to v7.21 with versions before v7.18.8 may either fail or brick the controller. See [700-Series Firmware Compatibility](#700-series-firmware-compatibility) for details.

Latest and stable releases:

- **7.21.7** (latest)
  - There is no direct download. Download [demo-applications.zip](https://github.com/SiliconLabs/gecko_sdk/releases/download/v4.5.0/demo-applications.zip) and extract the `zwave_ncp_serial_api_controller_BRD4202A.gbl` file manually.
  - *MD5 checksum:* `30a1234f98b5bfbca8cdaa732164b1e8`
- **7.18.8** (stable)
  - Download [zwave_ncp_serial_api_controller_BRD4202A.gbl](https://github.com/SiliconLabs/gecko_sdk/raw/refs/tags/v4.1.6/protocol/z-wave/Apps/bin/gbl/zwave_ncp_serial_api_controller_BRD4202A.gbl)
  - *MD5 checksum:* `fd779040e09d2c93fb30d16bdfda85f3`

Here are some shell commands (Linux, etc.) to download and extract the file from the `demo-applications.zip` file:

```console
# Download
wget https://github.com/SiliconLabs/gecko_sdk/releases/download/v4.5.0/demo-applications.zip

# unzip
unzip -o -j demo-applications.zip protocol/z-wave/Apps/bin/gbl/zwave_ncp_serial_api_controller_BRD4202A.gbl

# 7z
7z -y e demo-applications.zip protocol/z-wave/Apps/bin/gbl/zwave_ncp_serial_api_controller_BRD4202A.gbl

# Verify checksum
md5sum zwave_ncp_serial_api_controller_BRD4202A.gbl
```

## Zooz Z-Wave 800 Stick / GPIO Modules

- *ZAC93 800 Long Range GPIO module* is an 800-series controller based on the EFR32ZG23A chipset
- *ZST39 800 Long Range Z-Wave Stick* is an 800-series controller based on the EFR32ZG23A chipset

Zooz devices uses custom firmware, so you should not use any of the generic Silicon Labs firmware. Use only Zooz firmware.

Refer to the official Zooz update instructions and downloads:

- [Zooz OTA Firmware Files](https://www.support.getzooz.com/kb/article/1158-zooz-ota-firmware-files/)
- [How to Perform an OTW Firmware Update on Your ZST39 800 Long Range Z-Wave Stick](https://www.support.getzooz.com/kb/article/1276-how-to-perform-an-otw-firmware-update-on-your-zst39-800-long-range-z-wave-stick/)

## Other Downloads

- Download the Simplicity SDK 2025.6.2 [demo-applications.zip](https://github.com/SiliconLabs/simplicity_sdk/releases/download/v2025.6.2/demo-applications.zip) archive for all of the v7.24.4 firmware files.
- Download the Gecko SDK v4.5.0 [demo-applications.zip](https://github.com/SiliconLabs/gecko_sdk/releases/download/v4.5.0/demo-applications.zip) archive for all of the v7.21.7 firmware files.

## 700-Series Firmware Compatibility

This section applies to 700-series controllers which can be upgraded using the Silicon Labs Gecko SDK firmware.

There are a number of buggy firmware versions that have been released. Upgrading to one of these versions may fail, or even worse, brick the controller. Consult this version compatibility matrix before applying an upgrade:

![z-wave_OTW_update_map](https://github.com/user-attachments/assets/bf017705-6a6b-4ef7-a467-361e21c45922)

Find the row of your current SDK version on the left-most column of the matrix. Then find the column corresponding to the firmware version you intend to upgrade to. If the row/column intersecting cell contains `0x18`, then the update will fail. If the cell contains `Brick`, then the update will brick you controller. Only choose updates that indicate `Success`!

In general, if your version is v7.18 or earlier, the safest method is to upgrade to the latest v7.18 version first, then upgrade to the latest v7.21. Do not upgrade to any versions in-between those. Of course, consult your vendor's instructions first.

This compatibility matrix was provided in the Silicon Labs Z-Wave forum in a post titled [*Z-Wave v7.17.2*](https://community.silabs.com/s/question/0D5Vm00000JAwbsKAD/zwave-v7172?language=en_US). A direct download to the original attachment can be found at [z-wave_OTW_update_map](https://community.silabs.com/s/contentdocument/069Vm00000BZtbBIAT?language=en_US).

# Firmware Update Instructions

There are several ways to update the controller firmware. Choose the most convenient method or, when in doubt, the one recommended by your manufacturer.

## Z-Wave JS UI Update

You can use the controller OTW functionality of [Z-Wave JS UI](https://zwave-js.github.io/zwave-js-ui/) (version 8.8.2 or later).

1. Navigate to the ZUI Control Panel page
2. Select the blue FAB (floating action button), which is a floating round plus sign at the bottom of the screen
3. Select the "Advanced actions" button, which looks like a magic wand
4. Select "Update" under "Firmware update OTW"
5. Read the warning message
6. Select "File" to open the file selector, and choose the firmware file you downloaded from a source above
7. Select "UPDATE" to start the OTW update, and progress will be displayed in the message box on the top right of the UI

If the update fails, it is often recoverable. The controller will reboot into the bootloader menu and Z-Wave JS will fail to start. To recover you must re-configure Z-Wave JS UI to enter bootloader mode and try the update again. To do this:

1. Navigate to the ZUI Settings page
2. Go to the Z-Wave settings panel
3. Enable the "Bootloader only" option
4. Scroll to the bottom of the settings page and select "SAVE"
5. ZUI will reboot, *if* the controller is in a failed state the driver will pause on startup and allow interaction with the controller
6. Repeat the update settings above, and hope it works!
7. You can disable "Bootloader only" afterwards, although it has no effect when the controller is in a working state

## Home Assistant Z-Wave Integration Update

You can use the device update functionality provided by the [Z-Wave integration](https://www.home-assistant.io/integrations/zwave_js/) in Home Assistant (version 2023.3 or later).

1. Navigate to Settings -> Devices & Services -> Devices
2. Select your Z-Wave controller Device
3. Select "UPDATE" in the Device info panel
4. Read the warning message and select "YES" if you are sure
5. Select the "Upload Firmware" field to open the file selector, and choose the firmware file you downloaded from a source above, or drag and drop a file into the dialog box
6. Select "BEGIN FIRMWARE UPDATE" to start the OTW update, and  progress will be displayed in the dialog

If the update fails, it is often recoverable. The controller will reboot into the bootloader menu and Z-Wave JS will fail to start. **HA does not support recovery**. You will need to switch to Z-Wave JS and use its update recovery method (describe above), or use the flash utility method (described below).

## Z-Wave JS Flash Utility Update

Z-Wave JS provides a flash command line utility, [@zwave-js/flash](https://www.npmjs.com/package/@zwave-js/flash). It requires Node.js and npm:

```shell
npx -y @zwave-js/flash /dev/ttyUSB0 /path/to/fw/fw.gbl
```

Use the `--verbose` command line option to see detailed logging.

The flash utility can also recover the controller if it is stuck in the bootloader menu from a previous update failure.

> [!WARNING]
> Be sure to stop any other Z-Wave JS applications prior to running the above. Otherwise, the update can fail and the controller will be hung at the bootloader.

If you are using HAOS, you can run the `npx` utility within either of the Terminal/SSH add-ons. You will need to install the Node Package Manager (npm) first:

```console
apk add npm
```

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

> [!WARNING]
> Be sure to stop any other Z-Wave JS applications prior to running the above. Otherwise, the update can fail and the controller will be hung at the bootloader.

## Minicom and Z-Modem

Before Z-Wave JS supported OTW updates, the update procedure could be performed using the [Minicom](https://en.wikipedia.org/wiki/Minicom) terminal emulator. If for some reason you cannot use Z-Wave JS or other software, refer to the [archived instructions](https://github.com/kpine/zwave-js-server-docker/wiki/700-series-Controller-Firmware-Updates-(Linux)/81d1438cab11ef0f65f7f0f03dac9fea42d1eadc) to update manually with Minicom.
