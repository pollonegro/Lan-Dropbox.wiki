Why OpenWRT..
List of cool things that you could do with OpenWrt, aside from having it function as a router:

SSH Server for SSH Tunneling, VPN, BitTorrent Client, run Server Software (web server, IRC server, BitTorrent tracker..), perform Traffic-Shaping and QoS, create a Guest Network, capture and Analyze Network Traffic.. etc

In this case, also:

Tor anonymizing proxy, KMS Authenticating Server, Phishing captive portals, Intrusion detection/prevention systems...


First of all go check if there is firmware for this device on the official site.

![](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/2.png)

Look for the exact model

![](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/3.png)

Download it

![](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/4.png)

[Firmware for this device](http://archive.openwrt.org/chaos_calmer/15.05.1/ramips/mt7620/)

Fabric default interface:

![](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/5.png)
![](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/6.png)
![](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/7.png)

New OpenWRT interface:
![](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/9.png)

Set password and recommend changing the ip range by default 192.168.1.1 by 192.168.X.X so as not to cause conflict.

![Lan configuration](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/lan1.png)
![Ip configuration](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/lan2.png)

Activate ssh connection by lan, save and restart

![Ssh connection](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/ssh.png)

### Connect by ssh to 192.168.X.X with user:
root // password_selected



### A - Copy the OpenWrt’s root filesystem onto an external USB flash drive:
```console
opkg update
opkg install block-mount
opkg install fdisk
```

### B - Activate USB support and ext4 file system
```console
opkg install kmod-usb-storage
opkg install kmod-fs-ext4
opkg install e2fsprogs
fdisk -l
```

### C - Delete partition and create a new one
```console
fdisk /dev/sda

root@OpenWrt:~# fdisk /dev/sda
Command (m for help): d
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

### D - Format the drive to ex4.
```console
mkfs.ext4 /dev/sda1
```

### E - Create a mount point and mount the partition you just created.
```console
mkdir /mnt/sda1
mount /dev/sda1 /mnt/sda1
```

### F - Copy the current file system to the USB stick partition.
```console
mkdir -p /tmp/cproot
mount --bind / /tmp/cproot
tar -C /tmp/cproot -cvf - . | tar -C /mnt/sda1 -xf -
umount /tmp/cproot
```

### G - Install nano
```console
opkg install nano
```
### H - Next use fstab to mount the USB drive when it boots up and use it as root
```console
block detect > /etc/config/fstab (create the initial /etc/config/fstab if not exist) or 
nano /etc/config/fstab
```
### I - Add the following to the text file.
```console
config 'mount'
 option target /
 option device /dev/sda1
 option fstype ext4
 option options rw,sync
 option enabled 1
 option enabled_fsck 0
```
### J - Reboot and test.

###  So far, ap with OpenWRT and 4GB of space for tools, captures ... and also add anonymity with tor.

