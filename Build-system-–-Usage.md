(Partly based on the [OpenWRT buildsystem Usage](https://openwrt.org/docs/guide-developer/build-system/use-buildsystem)).

:warning: Do everything as normal user, don't use root user or sudo!

:warning: Do not build in a directory that has spaces in its full path

Write all command line commands for build system in a terminal window opened in the **`<buildsystem root>`** directory, e.g. **`~/buildroot-licheepi_zero/`** if you wrote the **git clone** command in your home folder (default terminal location).

The build system usage follows a fixed scenario, with some optional steps:

  - [Update the sources](#updating-sources-with-git)
  - [Configure the firmware image](#image-configuration) you want to obtain
  - [Start the build](#building-images). (automatically fetch or compile toolchain, unpack, patch, configure and cross-compile sources, and generate an image ready to be flashed)
  - Proceed with the [firmware flashing](#firmware-flashing) instructions

# Updating Sources with Git

:warning: Sources in the development branch change frequently. It is thus recommended to update them, so that you always work with the latest sources.

```bash
git pull
```
# Image Configuration

Here is a list of typical actions:
  - run `make licheepi_zero_defconfig` to set the default configuration for the build system and LicheePi Zero device;
  - run `make menuconfig` to modify the set of installed packages;
  - run `make uboot-menuconfig` to modify the U-Boot bootloader settings;
  - run `make linux-menuconfig` to modify the Linux kernel settings;
  - run `make busybox-menuconfig` to modify the set of installed Busybox plugins;
  - run `make sources` to download all dependency source files before the build, also enabling multi-core compilation and off-line builds;
  - run `make uboot-savedefconfig`, `uboot-update-defconfig`, `make linux-savedefconfig`, `make linux-update-defconfig` or `make busybox-savedefconfig` to save / update the default configuration from the current one for the corresponding subsystem;

## Setting the default configuration

```bash
make licheepi_zero_defconfig
```

will produce a default configuration of the target LicheePi Zero device and build system, including a check of dependencies and prerequisites for the build environment.

## Download sources and multi core compile (optional)
Before running the final make, it is best to issue the `make source` command first.

This step will pre-fetch all source code for all dependencies, this enables you compile with more CPU cores (for example, make -j9, for a 4 core, 8 thread CPU works great). 

Pre-fetching all source code also enables making off-line builds.

```bash
make source
```

## Modify the buildroot settings (optional)

The **build system configuration interface** handles the selection of the target platform, packages to be compiled, packages to be included in the firmware file, some kernel options, etc.

Start the build system configuration interface by writing the following command:

```bash
make menuconfig
```

This will update the dependencies of your existing configuration automatically, and you can now proceed to build your updated images. 

You will see a list of options. This list is really the top of a tree. You can select a list item, and descend into its tree.

To search for the package or feature in the tree, you can type the "/" key, and search for a string.  This will give you its locations within the tree.

For most packages and features, you have three options: ''y'', ''m'', ''n'' which are represented as follows:

  * pressing ''**y**'' sets the ''**<*>**'' built-in label\\ This feature will be enabled or this package will be compiled and included in the firmware image file.
  * pressing ''**m**'' sets the ''**<M>**'' modular label\\ This feature will be enabled or this package will be compiled, but **not** included in the firmware image file. This option is only available for the Linux kernel built with modules.
  * pressing ''**n**'' sets the ''**< >**'' excluded label\\ The source code will not be processed.

When you save your configuration, the file **`<buildroot dir>/.config`** will be created according to your configuration.

## Modify subsystem settings (optional)

As for the main buildroot settings, it is possible to modify the U-Boot bootloader, Linux kernel and Busybox settings by using the appropriate command (`make uboot-menuconfig`,`make linux-menuconfig` and `make busybox-menuconfig`, respectively).

The configuration menu is similar to the main buildroot menuconfig, and the same options.

When you save your configuration, the file **`<buildroot dir>/output/build/<subsystem>-<version>/.config`** will be created according to your configuration.

# Building Images
Everything is now ready for building the image(s), which is done with one single command:

```bash
make
```

## Building in the background
If you intend to use your system while building, you can have the build process use only idle I/O and CPU capacity like this (4 core, 8 thread CPU):

```bash
make source
ionice -c 3 nice -n19 make -j9
```

## Building single packages
When developing or packaging software, it is convenient to be able to build only the package in question (e.g. with package ''busybox''):

```bash
make busybox-build
```

For a rebuild:

```bash
make busybox-rebuild
```

## Spotting build errors
If for some reason the build fails, the easiest way to spot the error is to do:

```bash
make V=s 2>&1 | tee build.log | grep -i '[^_-"a-z]error[^_-.a-z]' 
```

The above saves a full verbose copy of the build output (with stdout piped to stderr) in ''build.log'' and shows errors on the screen (along with a few spurious instances of 'error').

## Cleaning Up
You might need to clean your _build environment_ every now and then. The following make targets are useful for that job:

### Clean less
Sometimes, you may just clean a single package (example with busybox):

```bash
make busybox/dirclean
```
### Clean

```bash
make clean
```

deletes all files creatd by build.

### Distclean

```bash
make distclean
```

deletes all non-source files (including .config). 'Distclean' is your basic "Full clean" operation.

:warning: In addition to all else, this will **erase your build configuration (`<buildroot_dir>/.config`)**. Use only if you need a "factory reset" of the build system!

There are numerous other functionalities in the build system, but the above should have covered some of the fundamentals.

For more options, please read the [Buildroot Manual](https://buildroot.org/downloads/manual/manual.html).

## Locating Images

After a successful build, the freshly built image(s) can be found below the newly created **`<buildroot_dir>/output/images`** directory.

E.g. if your **`<buildroot_dir>`** is **`~/buildroot-licheepi-zero`**, the binaries are in **`~/buildroot-licheepi-zero/output/images`**.

# Firmware flashing

If the build goes through without error, you are ready to [[flash the resulting images to an SD card|Flashing-the-image-file]].