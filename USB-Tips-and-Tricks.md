# USB Tips and Tricks

## Hard resetting a USB device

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

### Remove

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

### Add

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
