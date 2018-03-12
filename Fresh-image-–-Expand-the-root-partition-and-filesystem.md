# Expanding the root partition

By default, the SD Card image is created with a small size (~70MB including the invisible U-Boot partition, the VFAT partition containing the kernel image and device tree, and the root partition itself). The root partition is 54.1MB, filled to 19% by default. This is on purpose, in order to have a lightweight image file that is easy to copy and flash.

You can check that at the prompt of a freshly booted LicheePi Zero buildroot by entering:

```
# df -h
Filesystem                Size      Used Available Use% Mounted on
/dev/root                54.1M      9.5M     40.4M  19% /
devtmpfs                 26.9M         0     26.9M   0% /dev
tmpfs                    27.4M         0     27.4M   0% /dev/shm
tmpfs                    27.4M     28.0K     27.3M   0% /tmp
tmpfs                    27.4M     20.0K     27.3M   0% /run
```
In order to resize the root partition to fill in the whole SD card capacity, please enter:

```
# fdisk -u /dev/mmcblk0

The number of cylinders for this disk is set to 486192.
There is nothing wrong with that, but this is larger than 1024,
and could in certain setups cause problems with:
1) software that runs at boot time (e.g., old versions of LILO)
2) booting and partitioning software from other OSs
   (e.g., DOS FDISK, OS/2 FDISK)

Command (m for help): 
```

Type "p" to get a list of the current partitions:

```
Command (m for help): p
Disk /dev/mmcblk0: 15 GB, 15931539456 bytes, 31116288 sectors
486192 cylinders, 4 heads, 16 sectors/track
Units: sectors of 1 * 512 = 512 bytes

Device       Boot StartCHS    EndCHS        StartLBA     EndLBA    Sectors  Size Id Type
/dev/mmcblk0p1 *  0,16,17     1,21,20           1024      17407      16384 8192K  c Win95 FAT32 (LBA)
Partition 1 does not end on cylinder boundary
/dev/mmcblk0p2    1,21,21     8,186,50         17408     140287     122880 60.0M 83 Linux
Partition 2 does not end on cylinder boundary

Command (m for help): 
```

Write down the number corresponding to the "StartLBA" for the "/dev/mmcblk0p2" partition (here it is 17408), it is required later).

We will delete the second partition "/dev/mmcblk0p2" and re-create it at the same position, but filling the whole disk. In order to do so, please enter "`d`", "`2`", "`p`", "`n`", "`2`", "`p`", the number you saved above, "`<return>`" to take the default last sector, "`p`" and "`w`":

```
Command (m for help): d
Partition number (1-4): 2

Command (m for help): p
Disk /dev/mmcblk0: 15 GB, 15931539456 bytes, 31116288 sectors
486192 cylinders, 4 heads, 16 sectors/track
Units: sectors of 1 * 512 = 512 bytes

Device       Boot StartCHS    EndCHS        StartLBA     EndLBA    Sectors  Size Id Type
/dev/mmcblk0p1 *  0,16,17     1,21,20           1024      17407      16384 8192K  c Win95 FAT32 (LBA)
Partition 1 does not end on cylinder boundary

Command (m for help): n
Command action
   e   extended
   p   primary partition (1-4)
p
Partition number (1-4): 2
First sector (16-31116287, default 16): 17408
Last sector or +size or +sizeM or +sizeK (17408-31116287, default 31116287): Using default value 31116287

Command (m for help): p
Disk /dev/mmcblk0: 15 GB, 15931539456 bytes, 31116288 sectors
486192 cylinders, 4 heads, 16 sectors/track
Units: sectors of 1 * 512 = 512 bytes

Device       Boot StartCHS    EndCHS        StartLBA     EndLBA    Sectors  Size Id Type
/dev/mmcblk0p1 *  0,16,17     1,21,20           1024      17407      16384 8192K  c Win95 FAT32 (LBA)
Partition 1 does not end on cylinder boundary
/dev/mmcblk0p2    272,0,1     1023,3,16        17408   31116287   31098880 14.8G 83 Linux

Command (m for help): w
The partition table has been altered.
Calling ioctl() to re-read partition table
fdisk: WARNING: rereading partition table failed, kernel still uses old table: Device or resource busy
```

As the warning states it, the kernel is still using the old partition table, so it is recommended to reboot the system asap:

```
# reboot
```

# Expanding the root filesystem

Upon reboot, log in again and resize the root filesystem by entering:

```
# resize2fs /dev/mmcblk0p2
resize2fs 1.43.9 (8-Feb-2018)
Filesystem at /dev/mmcblk0p2 is mounted on /; on-line resizing r[   16.392821] EXT4-fs (mmcblk0p2): resizing filesystem from 61440 to 15549440 blocks
equired
old_desc_blocks = 1, new_desc_blocks = 60
[   17.422340] EXT4-fs (mmcblk0p2): resized filesystem to 15549440
[   17.465550] random: crng init done
The filesystem on /dev/mmcblk0p2 is now 15549440 (1k) blocks long.
```

Now you can see this the root filesystem is much larger, filling in the whole SD card:

```
# df -h
Filesystem                Size      Used Available Use% Mounted on
/dev/root                14.4G     11.0M     13.8G   0% /
devtmpfs                 26.9M         0     26.9M   0% /dev
tmpfs                    27.4M         0     27.4M   0% /dev/shm
tmpfs                    27.4M     28.0K     27.3M   0% /tmp
tmpfs                    27.4M     20.0K     27.3M   0% /run
```

You may now proceed to [[expand the virtual memory|Fresh-image-–-Expand-the-virtual-memory]].