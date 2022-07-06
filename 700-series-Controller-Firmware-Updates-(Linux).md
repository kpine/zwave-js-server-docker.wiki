# Overview

This guide describes how to perform Over-The-Wire (OTW) firmware upgrades for Z-Wave 700-series controllers, in a Linux (and MacOS) environment.

Other options:

- Temporarily relocate your USB controller to a Windows PC and use the Silicon Labs PC-Controller software
- `zw_programmer`: The Z/IP Gateway software includes this CLI utility to program the controller firmware. This requires obtaining access to the Z/IP Gateway SDK download and the ability to compile it, which will be difficult for most.
- `zpc`: The `zpc` service provided by the Silicon Labs [Unify SDK](https://siliconlabs.github.io/UnifySDK/userguide/html/index.html) has the ability to program the controller firmware. This requires obtaining access to a private GitHub project and the ability to compile it, which will be difficult for most.

Read on if you want to update from a Linux/MacOS installation using freely available tools.

## Equipment Used

The following hardware and software were used in the creation of this guide:

- Platform: Raspberry Pi4
- OS: Raspberry Pi OS 64-bit (Debian 10)
- Silicon Labs SLUSB001A USB controller
- minicom version 2.7.1
- lrzsz version 0.12.21

Any Unix-like OS (Linux, MacOS) that supports USB serial devices, minicom and lrzsz should work with this guide, although some tweaks may be necessary.

Confirmed to work with:

- Raspberry Pi4 and Ubuntu 20.04 64-bit [[*]](https://github.com/kpine/zwave-js-server-docker/issues/12#issue-1121260115)
- Raspberry Pi2 Model B and Raspberry Pi OS 32-bit
- Apple Silicon and MacOS, using homebrew installed [lrzsz](https://formulae.brew.sh/formula/lrzsz) and [minicom](https://formulae.brew.sh/formula/minicom) [[*]](https://github.com/kpine/zwave-js-server-docker/issues/14#issuecomment-1144506555)
- Synology NAS with a Debian 10.9 Docker container [[*]](https://github.com/kpine/zwave-js-server-docker/issues/21#issue-1294600160)

## References and Other How-Tos

- Silicon Labs
  - [Z-Wave 700: OTW of Controller](https://community.silabs.com/s/article/z-wave-700-otw-of-controller)
  - [Z-Wave 700: Programming UZB7 Controller Stick](https://community.silabs.com/s/article/z-wave-700-programming-uzb7-controller-stick)
- Aeotec
  - [Update Z-Stick 7 with Windows](https://aeotec.freshdesk.com/support/solutions/articles/6000252296-update-z-stick-7-sdk-7-15)
  - [Update Z-Stick 7 with Raspian OS / RPi](https://aeotec.freshdesk.com/support/solutions/articles/6000252997-update-z-stick-7-through-raspian-os)
- Zooz
  - [How to Perform an OTA Firmware Update on Your ZST10 700 Z-Wave Stick](https://www.support.getzooz.com/kb/article/931-how-to-perform-an-ota-firmware-update-on-your-zst10-700-z-wave-stick/#)
- node-zwave-js GitHub: [OTW Upgrade Issue](https://github.com/zwave-js/node-zwave-js/issues/2545)

# Firmware Files

Firmware files are distributed by Silicon Labs via the Z-Wave SDKs, and they are also provided by Aeotec. Currently no other vendors are known to be distributing the files.

There are currently two types of 700-series Z-Wave modules for gateways and controllers: EFR32ZG14 and ZGM130S. You will need to determine which of these modules your controller uses, because the firmware files are different for each. The update process will fail if the wrong file is used.

These controllers are known to use the EFR32ZG14 module:

- Aeotec Z-Pi 7
- Aeotec Z-Stick 7
- Silicon Labs UZB7 (SLUSB001A)

These controllers are known to use the ZGM130S module:

- Zooz ZST10 700

The firmware files have a `.gbl` file extension (Gecko Bootloader) and are named with the following formats:

- `ZW_SerialAPI_Controller_*_ZGM130S_REGION_*.gbl` for ZGM130S modules
- `ZW_SerialAPI_Controller_*_EFR32ZG14_REGION_*.gbl` for EFR32ZG14 modules.

As of SDK v7.17.00, Silicon Labs is distributing the firmware files as part of the [Gecko SDK](https://github.com/SiliconLabs/gecko_sdk) on GitHub. These public files can be downloaded without requiring a developer account or using the Silicon Labs [Simplicity Studio](https://www.silabs.com/developers/simplicity-studio) application.

Some vendors will distribute firmware files on their own, for example Aeotec. In this case, you may want to prefer the vendor release.

The Gecko SDK GitHub project is very large to clone or download. If all you need is to download the controller firmware, use GitHub's "Go to file" button to find the file you need. The entire list of files, which will be truncated, is [here](https://github.com/SiliconLabs/gecko_sdk/tree/gsdk_4.0/protocol/z-wave/Apps/bin/gbl).

# Downloads

For convenience, here are the latest US and EU region files:

- [ZW_SerialAPI_Controller_7_17_2_406_EFR32ZG14_REGION_US.gbl](https://github.com/SiliconLabs/gecko_sdk/raw/gsdk_4.0/protocol/z-wave/Apps/bin/gbl/ZW_SerialAPI_Controller_7_17_2_406_EFR32ZG14_REGION_US.gbl) - MD5 `d88e9e94d3df62c0c4d5c591fd88f5b6`
- [ZW_SerialAPI_Controller_7_17_2_406_EFR32ZG14_REGION_EU.gbl](https://github.com/SiliconLabs/gecko_sdk/raw/gsdk_4.0/protocol/z-wave/Apps/bin/gbl/ZW_SerialAPI_Controller_7_17_2_406_EFR32ZG14_REGION_EU.gbl) - MD5 `46ce88e5e61db37b9e96d906dcbc48a8`
- [ZW_SerialAPI_Controller_7_17_2_406_ZGM130S_REGION_US.gbl](https://github.com/SiliconLabs/gecko_sdk/raw/gsdk_4.0/protocol/z-wave/Apps/bin/gbl/ZW_SerialAPI_Controller_7_17_2_406_ZGM130S_REGION_US.gbl) - MD5 `6cc0961168d209221869bdfd64d5a138`
- [ZW_SerialAPI_Controller_7_17_2_406_ZGM130S_REGION_EU.gbl](https://github.com/SiliconLabs/gecko_sdk/raw/gsdk_4.0/protocol/z-wave/Apps/bin/gbl/ZW_SerialAPI_Controller_7_17_2_406_ZGM130S_REGION_EU.gbl) - MD5 `496d22f219b764277a88ba592b43c5a6`

The entire SDK, including firmware files, can also be downloaded as a zip file, from the official [releases page](https://github.com/SiliconLabs/gecko_sdk/releases).

# Preparation

All commands listed here are being executed as the `root` user, to avoid any problems with permissions.

1. Install minicom and file transfer utilities.

   ```shell
   apt install -y minicom lrzsz
   ```

1. Determine the path to the Z-Wave controller's serial device. For a UZB7 and other 700-series USB controllers, this will typically be `/dev/ttyUSB0`.

1. Set an environment variable for the USB path. This is used in commands below for easy copy and paste.

   ```shell
   export USBPATH=/dev/ttyUSB0
   ```

1. Create a minicom profile named `zwave` that configures the serial port for FW upload. This configures the following settings:

   - Set serial port speed.
   - Disable hardware flow control.
   - Hide all file transfer choices except xmodem upload.

   ```shell
   cat << EOF > /etc/minicom/minirc.zwave
   # Machine-generated file - use "minicom -s" to change parameters.
   pu pname1           YUNYY
   pu pname2           YUNYY
   pu pname4           NDNYY
   pu pname5           NDNYY
   pu pname6           YDNYN
   pu pname7           YUYNN
   pu pname8           NDYNN
   pu pname9           YUNYN
   pu updir            /tmp
   pu port             $USBPATH
   pu baudrate         115200
   pu bits             8
   pu parity           N
   pu stopbits         1
   pu rtscts           No
   EOF
   ```

   This is a one time setting and isn't necessary for future upgrades. The profile settings are stored in `/etc/minicom/minirc.zwave`.

1. Download or copy the controller firmware file to `/tmp`.

1. Stop zwavejs2mqtt or other zwave-js application so it doesn't interfere. Some users have reported that this step isn't necessary.

# Installation

All commands listed here are being executed as the `root` user, to avoid any problems with permissions.

1. Configure the serial port speed. minicom would normally do this, but we issue a couple commands from the shell.

   ```shell
   stty 115200 cs8 -cstopb -F $USBPATH
   ```

1. Soft-reset the controller and wait long enough for it to recover.

   ```shell
   printf '\x01\x03\x00\x08\xf4' > $USBPATH && sleep 10
   ```

1. Drop the controller into the bootloader.

   ```shell
   printf '\x01\x03\x00\x27\xDB' > $USBPATH && sleep 1
   ```

1. Start minicom to connect to the device console. Be sure to use the profile configured previously.

   ```shell
   minicom -o zwave
   ```

1. Press ENTER (one or more times) and you'll see the bootloader prompt. Enter `1` to upload the firmware. The letter `C` will be printed repeatedly to indicate that the controller is waiting for an upload.

   ```shell
   Gecko Bootloader v1.5.1
   1. upload gbl
   2. run
   3. ebl info
   BL >
   begin upload
   CCCC
   ```

1. Enter `CTRL-A s` to open the file upload dialog. `xmodem` will be the only option, so select it. Navigate the menu so the firmware file is highlighted and select it with Spacebar, then press Enter to upload.

1. When the upload finishes, select option `2` in the bootloader menu to run the new firmware. Some garbage characters will appear, meaning the firmware is running. Exit minicom with `CTRL-A q` and select `Yes` to exit.

1. Start zwavejs2mqtt or other zwave-js application. If for some reason you have soft-reset disabled in zwave-js (you shouldn't), be sure to issue a soft-reset prior to starting the application. Confirm the controller firmware has changed to the expected version.
