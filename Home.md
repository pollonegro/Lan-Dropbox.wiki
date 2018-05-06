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


