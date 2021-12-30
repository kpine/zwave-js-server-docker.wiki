# Overview

This guide describes how to perform Over-The-Wire (OTW) firmware upgrades for Z-Wave 700-series controllers, in a Linux environment.

If you already have the Silicon Labs PC-Controller software, and don't mind temporarily relocating the USB stick into a Windows PC, that is another solution.

If you have access to, and are familiar with building the Z/IP Gateway, then another option is to use the `zw_programmer` application. This CLI application is capable of upgrading firmware, which makes it the easiest option for Linux users, if you have the ability. This method is out of scope for this article.

Read on if you want to update from a Linux installation using freely available tools.

## Equipment Used
- Platform: Raspberry Pi4
- OS: Raspberry Pi OS 64-bit (Debian 10)
- Silicon Labs SLUSB001A USB controller
- minicom version 2.7.1

## Credits, References, and Other How-Tos
- Silicon Labs
  * [Z-Wave 700: OTW of Controller](https://community.silabs.com/s/article/z-wave-700-otw-of-controller)
  * [Z-Wave 700: Programming UZB7 Controller Stick](https://community.silabs.com/s/article/z-wave-700-programming-uzb7-controller-stick)
- Aeotec
  * [Update Z-Stick 7 with Windows](https://help.aeotec.com/support/solutions/articles/6000252296-update-z-stick-7-sdk-7-15)
  * [Update Z-Stick 7 with Raspian OS / RPi](https://help.aeotec.com/support/solutions/articles/6000252997-update-z-stick-7-through-raspian-os)
- node-zwave-js GitHub: [OTW Upgrade Issue](https://github.com/zwave-js/node-zwave-js/issues/2545)

# Firmware Files

Firmware files are distributed by Silicon Labs via the Z-Wave SDKs, and they are also provided by Aeotec. Currently no other vendors are known to be distributing the files.

There are currently two types of 700-series Z-Wave modules for gateways and controllers: EFR32ZG14 and ZGM130S. You will need to determine which of these modules your controller uses, because the firmware files are different for each. The update process will fail if the wrong file is used.

These controllers are known to use the EFR32ZG14 module:
* Aeotec Z-Pi 7
* Aeotec Z-Stick 7
* Silicon Labs UZB7 (SLUSB001A)

These controllers are known to use the ZGM130S module:
* Zooz ZST10 700

The firmware files have a `.gbl` file extension (Gecko Bootloader) and are named with the following formats:
* `ZW_SerialAPI_Controller_*_ZGM130S_REGION_*.gbl` for ZGM130S modules
* `ZW_SerialAPI_Controller_*_EFR32ZG14_REGION_*.gbl` for EFR32ZG14 modules.

For example, files for version 7.16.3 and the US region are named:
* `ZW_SerialAPI_Controller_7.16.3_297_EFR32ZG14_REGION_US.gbl`
* `ZW_SerialAPI_Controller_7.16.3_297_ZGM130S_REGION_US.gbl`

The Z-Wave SDKs for the current 700-series controllers are only available via the Silicon Labs [Simplicity Studio](https://www.silabs.com/developers/simplicity-studio) application. Accessing the installer download requires a Silicon Labs account, and the installer is a large 500+ MB download. The Silicon Labs articles listed above explain where to find the firmware files after installing the program. Simplicity Studio includes the Windows only PC-Controller software, so if you go this route you might just consider using that software instead.

Alternatively, if you have an Aeotec controller, you can download the files they provide, which are also compatible with any EFR32ZG14-based controller. See the Aeotec articles above for those download links. If you are using a Zooz controller, these files are not compatible.

There is one more option: the [Silicon Labs Gecko SDK](https://github.com/SiliconLabs/gecko_sdk) is now hosted on GitHub. The Gecko SDK provides embedded Z-Wave SDK utilities and applications, including firmware files. At this time though, only the 7.17.0.0 Pre-Certified SDK version is available. This is considered a "beta" release. If you don't mind being on the bleeding edge, you can download the [firmware files](https://github.com/SiliconLabs/gecko_sdk/tree/gsdk_4.0/protocol/z-wave/Apps/bin/gbl) directly from GitHub. Use GitHub's "Go to file" button to find the file you need. For convenience, here are the 7.17.0 US region files:
* [ZW_SerialAPI_Controller_7_17_0_284_EFR32ZG14_REGION_US.gbl](https://github.com/SiliconLabs/gecko_sdk/blob/991121c706578c9a2135b6f75cc88856e8c64bdc/protocol/z-wave/Apps/bin/gbl/ZW_SerialAPI_Controller_7_17_0_284_EFR32ZG14_REGION_US.gbl)
* [ZW_SerialAPI_Controller_7_17_0_284_ZGM130S_REGION_US.gbl](https://github.com/SiliconLabs/gecko_sdk/blob/991121c706578c9a2135b6f75cc88856e8c64bdc/protocol/z-wave/Apps/bin/gbl/ZW_SerialAPI_Controller_7_17_0_284_ZGM130S_REGION_US.gbl)

I would expect future (non-beta) Z-Wave SDK releases to be included with new Gecko SDK [releases](https://github.com/SiliconLabs/gecko_sdk/releases), so keep an eye out.

# Preparation

All commands listed here are being executed as the `root` user, to avoid any problems with permissions.

1. Install minicom and file transfer utilities.
```shell
$ apt install -y minicom lrzsz
```

2. Determine the path to the Z-Wave controller's serial device. For a UZB7 and other 700-series USB controllers, this will typically be `/dev/ttyUSB0`. 

3. Set an environment variable for the USB path. This is used in commands below for easy copy and paste.

```shell
$ export USBPATH=/dev/ttyUSB0
```

4. Create a minicom profile named `zwave` that configures the serial port for FW upload. This configures the following settings:

* Configures serial port speed.
* Disables hardware flow control.
* Removes all file transfer options except xmodem upload.

```shell
$ cat << EOF > /etc/minicom/minirc.zwave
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

5. Download or copy the controller firmware file to `/tmp`.

6. Stop zwavejs2mqtt or other zwave-js application so it doesn't interfere. Some users have reported that this step isn't necessary.


# Installation

All commands listed here are being executed as the `root` user, to avoid any problems with permissions.

1. Configure the serial port speed. minicom would normally do this, but we issue a couple commands from the shell.

```shell
$ stty 115200 cs8 -cstopb -F $USBPATH
```

2. Soft-reset the controller and wait long enough for it to recover.

```shell
$ printf '\x01\x03\x00\x08\xf4' > $USBPATH && sleep 10
```

3. Drop the controller into the bootloader.

```shell
$ printf '\x01\x03\x00\x27\xDB' > $USBPATH && sleep 1
```

4. Start minicom to connect to the device console. Be sure to use the profile configured previously.

```shell
$ minicom -o zwave
```

5. Press ENTER (one or more times) and you'll see the bootloader prompt. Enter `1` to upload the firmware. The letter `C` will be printed repeatedly to indicate that the controller is waiting for an upload.

```shell
Gecko Bootloader v1.5.1
1. upload gbl
2. run
3. ebl info
BL >
begin upload
CCCC
```

6. Enter `CTRL-A s` to open the file upload dialog. `xmodem` will be the only option, so select it. Navigate the menu so the firmware file is highlighted and select it with Spacebar, then press Enter to upload.

7. When the upload finishes, select option `2` in the bootloader menu to run the new firmware. Some garbage characters will appear, meaning the firmware is running. Exit minicom with `CTRL-A q` and select `Yes` to exit.

8. Start zwavejs2mqtt or other zwave-js application. If for some reason you have soft-reset disabled in zwave-js (you shouldn't), be sure to issue a soft-reset prior to starting the application. Confirm the controller firmware has changed to the expected version.