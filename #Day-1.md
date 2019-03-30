* /boot/uEnv.txt: boot parameters

## Connect to bbgw

```sh
ssh root@192.168.7.2
```

## Software Specs

The Beaglebone Green Wireless has a lot of preinstalled software:
* Window Manager: LXDE
* Development IDE: Cloud9

## Check disk

```sh
root@beaglebone:~# fdisk -l

Disk /dev/mmcblk0: 3.7 GiB, 3909091328 bytes, 7634944 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x00000000

Device         Boot Start     End Sectors  Size Id Type
/dev/mmcblk0p1 *     2048 7634943 7632896  3.7G 83 Linux

Disk /dev/mmcblk0boot1: 2 MiB, 2097152 bytes, 4096 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk /dev/mmcblk0boot0: 2 MiB, 2097152 bytes, 4096 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
root@beaglebone:~# df -h
Filesystem      Size  Used Avail Use% Mounted on
udev             10M     0   10M   0% /dev
tmpfs            99M  8.3M   91M   9% /run
/dev/mmcblk0p1  3.6G  2.0G  1.4G  59% /
tmpfs           247M     0  247M   0% /dev/shm
tmpfs           5.0M  4.0K  5.0M   1% /run/lock
tmpfs           247M     0  247M   0% /sys/fs/cgroup
root@beaglebone:~# cat /proc/partitions 
major minor  #blocks  name

 179        0    3817472 mmcblk0
 179        1    3816448 mmcblk0p1
 179       16       2048 mmcblk0boot1
 179        8       2048 mmcblk0boot0
root@beaglebone:~#
root@beaglebone:~# lsblk
NAME         MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
mmcblk0boot0 179:8    0    2M  1 disk 
mmcblk0boot1 179:16   0    2M  1 disk 
mmcblk0      179:0    0  3.7G  0 disk 
`-mmcblk0p1  179:1    0  3.7G  0 part /
 
```

## Links

* http://wiki.seeedstudio.com/BeagleBone_Green_Wireless/
* https://elinux.org/Beagleboard:BeagleBoneBlack_Debian
* http://kingofprotons.blogspot.com/p/connecting-with-beaglebone.html