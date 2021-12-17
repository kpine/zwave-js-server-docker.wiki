# Overview

This guide describes how to perform Over-The-Wire (OTW) firmware upgrades for Z-Wave 700-series controllers, in a Linux environment.

If you already have the Silicon Labs PC-Controller software, and don't mind temporarily relocating the USB stick into a Windows PC, that is another solution.

Read on if you want to update from a Linux installation using freely available tools.

## Equipment Used
- Platform: Raspberry Pi4
- OS: Raspberry Pi OS 64-bit (Debian 10)
- Silicon Labs SLUSB001A USB controller
- minicom version 2.7.1

## Credits, References, and Other How-Tos
- Silicon Labs: [Z-Wave 700: Programming UZB7 Controller Stick](https://siliconlabs.force.com/s/article/z-wave-700-programming-uzb7-controller-stick?s1oid=00DA0000000L2) (login required)
- Aeotec: [Update Z-Stick 7 with Windows](https://help.aeotec.com/support/solutions/articles/6000252296-update-z-stick-7-sdk-7-15)
- node-zwave-js Github: [OTW Upgrade Issue](https://github.com/zwave-js/node-zwave-js/issues/2545)


# Preparation

All commands are listed here are executed as the `root` user.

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

6. Stop zwavejs2mqtt or other zwave-js application so they don't interfere.


# Installation

All commands are listed here are executed as the `root` user.

1. Configure the serial port speed. minicom would normally do this, but we issue a couple commands from the shell.

```shell
$ stty 115200 cs8 -cstopb -F $USBPATH
```

2. Soft-reset the controller and wait long enough for it to be re-discovered.

```shell
$ printf '\x01\x03\x00\x08\xf4' > $USBPATH && sleep 10
```

If you have other USB devices then the soft-reset might change the USB path. Adjust `USBPATH` as needed.

3. Drop the controller into the bootloader.

```shell
$ printf '\x01\x03\x00\x27\xDB' > $USBPATH && sleep 1
```

4. Start minicom to connect to the device console. Be sure to use the profile configured previously.

```shell
$ minicom -o zwave
```

5. Press ENTER (one or more times) and you'll see the bootloader prompt. Enter `1` to flash the FW. The letter `C` will be printed repeatedly to indicate that the controller is waiting for an upload.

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

7. When the upload finishes, select option `2` in the bootloader menu to run the new firmware. Some garbage characters will appear, meaning the firmware is rnning. Exit minicom with `CTRL-A q` and select `Yes` to exit.

8. Soft reset the controller once more. This is probably not necessary, I just did it as a precaution.
```shell
$ printf '\x01\x03\x00\x08\xf4' > $USBPATH && sleep 10
```

9. Restart zwavejs2mqtt or whichever zwave-js application you are using. Confirm the controller firmware has changed.