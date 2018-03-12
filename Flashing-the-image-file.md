:warning: Do everything as normal user, don't use root user or sudo!

:warning: Do not build in a directory that has spaces in its full path

Write all command line commands for build system in a terminal window opened in the **`<buildsystem root>`** directory, e.g. **`~/buildroot-licheepi_zero/`** if you wrote the **git clone** command in your home folder (default terminal location).

# Locating Images

After a successful build, the freshly built image(s) can be found below the newly created `<buildroot_dir>/output/images` directory.

E.g. if your **`<buildroot_dir>`** is **`~/buildroot-licheepi-zero`**, the binaries are in **`~/buildroot-licheepi-zero/output/images`**.

```bash
$ tree output/images/
output/images/
├── boot.scr
├── boot.vfat
├── rootfs.ext2
├── rootfs.ext4 -> rootfs.ext2
├── sdcard.img
├── sun8i-v3s-licheepi-zero-dock.dtb
├── sun8i-v3s-licheepi-zero.dtb
├── u-boot.bin
├── u-boot-sunxi-with-spl.bin
└── zImage
```
Here, the image to consider for flashing is **`sdcard.img`** file.

# Flashing image from the command line

## Finding out the SD card device

After inserting the SD card into your host machine, one safe way to find out what is the corresponding device is to use the `lsblk` command:

```bash
$ lsblk
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
sda      8:0    0 119,2G  0 disk 
├─sda1   8:1    0 111,4G  0 part /
├─sda2   8:2    0     1K  0 part 
└─sda5   8:5    0   7,9G  0 part [SWAP]
sdb      8:16   0 931,5G  0 disk 
├─sdb1   8:17   0   300M  0 part 
├─sdb2   8:18   0 923,3G  0 part /home/user/devel
└─sdb7   8:23   0   7,9G  0 part 
sdc      8:32   1  14,9G  0 disk 
├─sdc1   8:33   1     8M  0 part /media/user/B2DA-DA8D
└─sdc2   8:34   1  14,8G  0 part /media/user/97e98e2f-fba9-44ad-84e1-3fc70e41d15f
sr0     11:0    1  1024M  0 rom  

```
You need to pay attention for which device the "RM" column is set to 1: in this example, it is "sdc", with 2 partitions that are already present and have been mounted (this may not be the case).

If some of the SD card partitions are mounted, you will have to unmount them using:

```bash
sudo umount /dev/sdx1 /dev/sdx2
```

where "x" is the device for the SD card determined above  ("c" in our case).

## Flashing the image

This is performed by the command:

```bash
sudo dd if=<buildroot_dir>/output/images/sdcard.img of=/dev/sdx
```
where "x" is the device for the SD card determined above  ("c" in our case).

# Flashing using a GUI tool

Alternatively, you can flash the image using the Etcher graphical tool to burn the image to the SD card safely and on any platform:

Download this free tool from https://etcher.io/

![Etcher GUI](https://etcher.io/static/screenshot.gif)

You can now insert the SD card into your LicheePi Zero board, and power it up.

After [[booting|Fresh-image-–-Booting]], there are some intial tasks to perform:
* [[Expand the root partition and filesystem|Fresh-image-–-Expand-the-root-partition-and-filesystem]]
* [[Expand the virtual memory|Fresh-image-–-Expand-the-virtual-memory]]
* [[Turn on Wi-Fi|Fresh-image-–-Turn-on-Wi-Fi]]