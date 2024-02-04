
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