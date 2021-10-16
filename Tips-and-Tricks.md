# Hard resetting a USB device

Unbinding and re-binding the USB driver can simulate physically removing and re-inserting the USB stick. These commands require the root user or sudo.

First find the bus id of the USB stick, specifying its device path (`/dev/ttyUSB0` here):

```
$ udevadm info -q all /dev/ttyUSB0 | grep DEVPATH
E: DEVPATH=/devices/platform/scb/fd500000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0/usb1/1-1/1-1.4/1-1.4:1.0/ttyUSB0/tty/ttyUSB0
```

In the above example, the bus id is `1-1.4`. You can confirm this by listing the usb driver path, where we see `1-1.4`.

```
$ ls /sys/bus/usb/drivers/usb
1-1  1-1.3  1-1.4  2-2  bind  uevent  unbind  usb1  usb2
```

For a 500-series controller, the bus id observed was `1-3`, so it will vary depending on the type of controller.

## Remove

To remove, or unbind the device, write the bus id to the unbind file:

```
$ echo "1-1.4" > /sys/bus/usb/drivers/usb/unbind
```

If you're watching the system logs or dmesg, you might see something like this:

```
[1020191.886070] cp210x ttyUSB0: cp210x converter now disconnected from ttyUSB0
[1020191.887599] cp210x 1-1.4:1.0: device disconnected
```

Or you might not see anything. The above message was displayed for a 700-series controller, while a 500-series did not log anything. The device path `/dev/ttyUSB0` will no longer be present.

## Add

To re-add, or bind the device, write the bus id to the bind file:

```
$ echo "1-1.4" > /sys/bus/usb/drivers/usb/bind
```

`dmesg` showed:

```
[1020740.342487] cp210x 1-1.4:1.0: cp210x converter detected
[1020740.355019] usb 1-1.4: cp210x converter now attached to ttyUSB0
```

The device path `/dev/ttyUSB0` will be present again.

# Soft resetting a Z-Wave controller with the Serial API

The Z-Wave Serial API defines a command to perform a soft reset. This command is required prior to performing some device actions such as changing the RF region or restoring an NVM backup.

You can send a reset command by directly writing it to the serial port.

```text
$ printf '\x01\x03\x00\x08\xf4' > /dev/ttyACM0
```

In the case of the UZB3 (Silicon Labs 500-series controller) this results in the USB device being removed and added. The effect is the same as the hard reset, but performed differently.

```text
[3870490.095837] usb 1-3: USB disconnect, device number 41
[3870490.407383] usb 1-3: new full-speed USB device number 42 using xhci_hcd
[3870490.556570] usb 1-3: New USB device found, idVendor=0658, idProduct=0200, bcdDevice= 0.00
[3870490.556575] usb 1-3: New USB device strings: Mfr=0, Product=0, SerialNumber=1
[3870490.556578] usb 1-3: SerialNumber: E2061B02-4A02-0114-3A06-FD1871291660
[3870490.562969] cdc_acm 1-3:1.0: ttyACM0: USB ACM device
```

If Z-Wave JS is running, it will detect that the serial port was disconnected and throw an error. If the application detects the error it can try and reload the driver, and the network will be restarted. Currently zwavejs2mqtt properly handles this, but zwave-js-server [does not](https://github.com/zwave-js/zwave-js-server/issues/416).

The same command used with a UZB7 (Silicon Labs 700-series controller) did not exhibit a USB disconnect. Instead, the device will send a `FUNC_ID_SERIAL_API_STARTED` command to the driver software (Z-Wave JS), and if it's running it will just log that the message was received. Meanwhile the network will continue to operate without as if nothing happened.