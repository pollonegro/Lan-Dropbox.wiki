# Welcome to the Lan-Dropbox wiki-nstructions!!!

I needed a wireless access point with some network functions for home and I found this Chinese model at a good price in which OpenWRT and some tools can be installed.

![](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/1.png)

### Go check if there is firmware for this device on the official site.

![](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/2.png)
![](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/3.png)
![](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/4.png)

## 1 INSTALL OPENWRT:
http://archive.openwrt.org/chaos_calmer/15.05.1/ramips/mt7620/
![](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/5.png)
![](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/6.png)
![](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/7.png)
![](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/9.png)

### Copy the OpenWrt’s root filesystem onto an external USB flash drive:
```console
opkg update
opkg install block-mount
opkg install fdisk
```

### Activate USB support and ext4 file system
```console
opkg install kmod-usb-storage
opkg install kmod-fs-ext4
opkg install e2fsprogs
fdisk -l
```

### Delete partition and create a new one
```console
fdisk /dev/sda

root@OpenWrt:~# fdisk /dev/sdaCommand (m for help): d
Selected partition 1
Partition 1 has been deleted.

Command (m for help): w
The partition table has been altered.
Calling ioctl() to re-read partition table.
Syncing disks.

Create the new partition, 
root@OpenWrt:~# fdisk /dev/sda

Welcome to fdisk (util-linux 2.25.2).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.

Command (m for help): n
Partition type
 p primary (0 primary, 0 extended, 4 free)
 e extended (container for logical partitions)
Select (default p): p
Partition number (1-4, default 1): 
First sector (2048-61489151, default 2048): 
Last sector, +sectors or +size{K,M,G,T,P} (2048-61489151, default 61489151):

Created a new partition 1 of type 'Linux' and of size 29.3 GiB.

Command (m for help): w
The partition table has been altered.
Calling ioctl() to re-read partition table.
Syncing disks.
```

### Format the drive to ex4.
```console
kfs.ext4 /dev/sda1
```

![](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/9.png)

### Create a mount point and mount the partition you just created.
```console
mkdir /mnt/sda1
mount /dev/sda1 /mnt/sda1
```

### Copy the current file system to the USB stick partition.
```console
mkdir -p /tmp/cproot
mount --bind / /tmp/cproot
tar -C /tmp/cproot -cvf - . | tar -C /mnt/sda1 -xf -
umount /tmp/cproot
```

### Install nano
```console
opkg install nano
```
### Next use fstab to mount the USB drive when it boots up and use it as root
```console
block detect > /etc/config/fstab (create the initial /etc/config/fstab if not exist) or 
nano /etc/config/fstab
```
Add the following to the text file.
```console
config 'mount'
 option target /
 option device /dev/sda1
 option fstype ext4
 option options rw,sync
 option enabled 1
 option enabled_fsck 0
```
### Restart and test:
```console

```
###We see the space with df:
```console``
df
```

## So far, ap with OpenWRT and 4GB of space for tools, captures ... and also add anonymity with tor.


```console

```

```console

```

```console

```

```console

```

```console

```


















```console

```