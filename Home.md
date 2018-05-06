Welcome to the Lan-Dropbox wiki!

I needed a wireless access point with some network functions for home and I found this Chinese model at a good price in which OpenWRT and some tools can be installed.

![](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/1.png)

Go check if there is firmware for this device on the official site.

![](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/2.png)
![](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/3.png)
![](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/4.png)

INSTALL OPENWRT:
http://archive.openwrt.org/chaos_calmer/15.05.1/ramips/mt7620/
![](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/5.png)
![](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/6.png)
![](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/7.png)
![](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/9.png)

Copy the OpenWrt’s root filesystem onto an external USB flash drive:
```console
opkg update
opkg install block-mount
opkg install fdisk
```

Activate USB support and ext4 file system
```console
opkg install kmod-usb-storage
opkg install kmod-fs-ext4
opkg install e2fsprogs
```


First, install fdisk, a tool to tell you info about attached devices:
```console
root@OpenWrt:~# fdisk -l
...
Disk /dev/sda: 4229 MB, 4229496832 bytes
255 heads, 63 sectors/track, 514 cylinders, total 8260736 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk identifier: 0x00933453

   Device Boot      Start         End      Blocks   Id  System
/dev/sda1              63     8257409     4128673+  83  Linux
```

Mount the drive on the mount point you just created

```console
mkdir /mnt/sda1
```

Copy the root filesystem from the router’s inbuilt flash to the USB drive with these commands

```console
mkdir -p /tmp/cproot
mount --bind / /tmp/cproot
tar -C /tmp/cproot -cvf - . | tar -C /mnt/sda1 -xf -
umount /tmp/cproot
```

You now have a USB drive with a copy of your router’s filesystem on it. The next step is to make it automatically mount when you boot up, and use it as root.

Edit /etc/config/fstab

```console
nano /etc/config/fstab
opkg update
opkg install nano
```

Add the following to the file:

```console
config mount
        option target        /
        option device        /dev/sda1
        option fstype        ext3
        option options       rw,sync
        option enabled       1
        option enabled_fsck  0
```

Reboot and Check
When you reboot, you should now be running OpenWrt from your USB stick.

Check your current mounts with this command:

```console
mount
```

Output should be something similar to the following:

```console
root@OpenWrt:~# mount
rootfs on / type rootfs (rw)
/dev/root on /rom type squashfs (ro,relatime)
proc on /proc type proc (rw,noatime)
sysfs on /sys type sysfs (rw,noatime)
tmpfs on /tmp type tmpfs (rw,nosuid,nodev,noatime,size=63340k)
tmpfs on /dev type tmpfs (rw,noatime,size=512k,mode=755)
devpts on /dev/pts type devpts (rw,noatime,mode=600)
/dev/sda1 on / type ext4 (rw,sync,relatime,user_xattr,barrier=1,data=ordered)
debugfs on /sys/kernel/debug type debugfs (rw,relatime)
none on /proc/bus/usb type usbfs (rw,relatime)
```

See how much space you’ve created for exciting packages with this command:

`df -h`

Which should show you something like this:

```console
root@OpenWrt:~# df -h
Filesystem                Size      Used Available Use% Mounted on
rootfs                    3.9G    157.1M      3.6G   4% /
/dev/root                 2.0M      2.0M         0 100% /rom
tmpfs                    61.9M    932.0K     60.9M   1% /tmp
tmpfs                   512.0K         0    512.0K   0% /dev
/dev/sda1                 3.9G    157.1M      3.6G   4% / 
```


