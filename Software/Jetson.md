# Setup

### Bringup

Use the `robot_upstart` package to run a launch file on boot

```bash
$ sudo apt install ros-noetic-robot-upstart
$ rosrun robot_upstart install <pkg>/launch/<file>.launch --job <service_name> --symlink
$ sudo systemctl daemon-reload
$ sudo systemctl start <service_name>
```

Then edit the service script with

```bash
$ sudo vim /usr/sbin/<service_name>-start
```

Find the line with `export ROS_HOSTNAME=$(hostname)` and replace it with `export ROS_IP=192.168.2.3`

### GPIO

Bringup as currently written relies on GPIO. In order to run GPIO code, regular users need read/write access to `/dev/gpiomem`

```bash
$ chmod o+rw /dev/gpiomem
```

To permanently allow this

```bash
$ sudo usermod -a -G dialout pi
$ sudo apt install rpi.gpio-common
```

### Persistent Bottom Camera Device Name

In `/etc/udev/rules.d`, add a file named `25-myvideorules.rules` with the following content

```plaintext
SUBSYSTEM=="video4linux", ATTRS{name}=="H264 USB Camera: USB Camera", ATTRS{index}=="0", SYMLINK+="botcam"
```

If the name of the camera is different, find it by running

```plaintext
udevadm info -a -p $(udevadm info -q path -p /class/video4linux/video0)
```

Where `video0` is the capture device name under `/dev` (for example, `/dev/video0`)

Then restart or run

```plaintext
sudo udevadm control --reload-rules && udevadm trigger
```

The camera will now be available under `/dev/botcam`

# Boot options

The jetson now has 2 boot options. You can use the old SD card labeled as Xavier backup or the new, faster(?), boot option. Default will be the new faster method.

## To switch to the old boot:

Plug the sd card into the SD card slot on the carrier board.

Run `df -h` and see and see the options available.

Usually the secondary sd card will be `/dev/mmcblk1p1`.

Copy the address above

Run `sudo vim /boot/extlinux/extlinux.conf`

You will then edit the line with APPEND change `root=/dev/mmcblk0p1` to `root=/dev/mmcblk1p1`

Reboot and you will now be booted into the SD card

## Switching back to internal memory boot

Run `df -h`. If you do not see the internal memory launch disk and mount the 16gb `sd card reader`

Run `sudo vim /media/mrobosub/{random_assigned_name}/boot/extlinux.conf`

You will then edit the line with APPEND change `root=/dev/mmcblk1p1` to `root=/dev/mmcblk0p1`

Reboot and you will now be booted into the internal memory

# Reflashing the Jetson

https://wiki.seeedstudio.com/reComputer_A205_Flash_System/

(Hopefully, you never need this)

This is the guide to booting the Jetson with internal memory, the guide also links to setting up the SD card slot. The current setup is that all python packages are downloaded to the sd card via changing PYTHONPATH.