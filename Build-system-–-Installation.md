(Partly based on the [OpenWRT buildsystem Installation](https://openwrt.org/docs/guide-developer/build-system/install-buildsystem)).

Buildroot is designed to run on Linux systems. A case-sensitive filesystem is required.

It is required that you use a Linux distribution (for example [Debian](https://en.wikipedia.org/wiki/Debian)), either a standalone installation or one running in a virtual environment ([Virtualbox](https://en.wikipedia.org/wiki/VirtualBox), [VMware](https://en.wikipedia.org/wiki/VMware), [Qemu](https://en.wikipedia.org/wiki/QEMU), [Docker](https://en.wikipedia.org/wiki/Docker_%28software%29) or [Vagrant](https://en.wikipedia.org/wiki/Vagrant_%28software%29)).

Ubuntu under [Windows Subsystem for Linux](https://en.wikipedia.org/wiki/Windows_Subsystem_for_Linux) is not an officially supported environment, but it may work. [Cygwin](https://en.wikipedia.org/wiki/Cygwin) (Windows) is NOT supported because the file system isn't case-sensitive.

## Prerequisites

To generate a flashable firmware image file with a size of e.g. 8MB, you need:
  * ca. 125 MB of hard disk space for the build system
  * ca. 325 MB of hard disk space for source packages downloaded during build
  * ca. 3-4 GB of available hard disk space to build (i.e. cross-compile) and generate the firmware file
  * ca. 1-4 GB of RAM are needed for the compilation stage.(4GB of RAM are required for compilation of x86 firmwares)

:bulb: You may need more space if you add more packages.

## Install procedure on Linux

  - Install ''[git](https://en.wikipedia.org/wiki/Git)'' , to conveniently download the source code, and your distro's default "[build tools](https://en.wikipedia.org/wiki/GNU_Build_System)" metapackage to do the cross-compilation process
  - Some packages might not available over git but only via "[subversion](https://en.wikipedia.org/wiki/Apache_Subversion)" (short: ''svn'') or "[mercurial](https://en.wikipedia.org/wiki/Mercurial)". If you want to obtain their source-code, you need to install svn and mercurial as well
  - Install other prerequisite packages, as indicated in the table and examples below
  - Set (or unset) proper environment variables:
    * ''SED'' should not be set.  If it is, run ''`unset SED`'' before compiling.
    * ''GREP_OPTIONS'' should not have ''--initial-tab'' or other options affecting its output

## Table of known prerequisites

This table contains the package name for each build prerequisite in different GNU/Linux and Unix like distributions.

Prerequisite | Debian | SUSE | Red Hat | OS X (via MacPorts) | Fedora | Arch | Gentoo
------------ | ------ | ---- | ------- | ------------------- | ------ | ---- | ------
asciidoc         | asciidoc | asciidoc | asciidoc | asciidoc | asciidoc | asciidoc | app-text/asciidoc
[GNU Bash](https://en.wikipedia.org/wiki/Bash_%28Unix_shell%29) | bash |bash| bash | bash | bash| bash| app-shells/bash
[GNU bc](https://en.wikipedia.org/wiki/Bc_%28programming_language%29#GNU_bc) | bc| bc| | | bc| bc| sys-devel/bc
[GNU Binutils](https://en.wikipedia.org/wiki/GNU_Binutils) | binutils | binutils| binutils| binutils| binutils| binutils| sys-devel/binutils
[bzip2](https://en.wikipedia.org/wiki/Bzip2)     | bzip2 | bzip2| bzip2| bzip2| bzip2| bzip2| app-arch/bzip2
fastjar          | fastjar|fastjar| libgcj| fastjar| libgcj| fastjar| app-arch/fastjar
[flex](https://en.wikipedia.org/wiki/Flex_%28lexical_analyser_generator%29) | flex|flex| flex | flex| flex| flex| sys-devel/flex
[git](https://en.wikipedia.org/wiki/Git) | git-core| git-core| git | git-core | git | git| dev-vcs/git
[GNU C++ Compiler](https://en.wikipedia.org/wiki/GNU_Compiler_Collection)  | g++| gcc-c++| gcc-c++| ?| gcc-c++| gcc | sys-devel/gcc
[GNU C Compiler](https://en.wikipedia.org/wiki/GNU_Compiler_Collection)    | gcc| gcc| gcc| ?| gcc| gcc| sys-devel/gcc
getopt           | util-linux | util-linux | util-linux | getopt| util-linux | util-linux | sys-apps/util-linux
[GNU awk](https://en.wikipedia.org/wiki/AWK)   | gawk| gawk| gawk| gawk| gawk| gawk| sys-apps/gawk
gtk2.0-dev       | libgtk2.0-dev| gtk2-devel| gtk2-devel| gtk2| gtk2-devel| gtk2 | x11-libs/gtk+:2
intltool-update  | intltool| intltool| intltool| intltool| intltool| intltool | dev-util/intltool
jikes            | [jikespg](http://packages.debian.org/jessie/jikespg) | jikes| ?| jikes| ---| | dev-java/jikes
libz, libz-dev   | zlib1g-dev | zlib-devel| zlib-devel| zlib| zlib-devel| zlib | sys-libs/zlib
Mercurial / hg   | | mercurial| | | hg | | dev-vcs/mercurial
make             | make | make| make | gmake| make| make | sys-devel/make
mkisofs          | genisoimage | genisoimage| ?| ?| genisoimage| cdrkit | virtual/cdrtools
[ncurses](https://en.wikipedia.org/wiki/Ncurses)   | libncurses5-dev| ncurses-devel| ncurses-devel| ncurses| ncurses-devel| ncurses | sys-libs/ncurses
openssl/ssl.h    | libssl-dev| libopenssl-devel| openssl-devel| openssl| openssl-devel| openssl | dev-libs/openssl
patch| patch     | patch | patch | patchutils| patch| patch | sys-devel/patch
perl-ExtUtils-MakeMaker| perl-modules | perl-ExtUtils-MakeMaker| perl-ExtUtils-MakeMaker| p5-extutils-makemaker| perl-ExtUtils-MakeMaker| perl-extutils-makemaker | virtual/perl-ExtUtils-MakeMaker
python2.6-dev    | python2.6-dev | python-devel| ?| python26| python-devel | python2 | dev-lang/python:2.6
rsync            | rsync| rsync| rsync | rsync| rsync| rsync | net-misc/rsync
ruby             | ruby| ruby | ?| ruby| ruby| ruby | dev-lang/ruby
sdcc             | sdcc| sdcc| sdcc| sdcc| sdcc| sdcc | dev-embedded/sdcc
unzip            | unzip| unzip| unzip| unzip| unzip| unzip | app-arch/unzip
[GNU Wget](https://en.wikipedia.org/wiki/Wget)  | wget | wget| wget| wget| wget| wget | net-misc/wget
xgettext         | gettext| gettext-tools| gettext | gettext| gettext| gettext | sys-devel/gettext
xsltproc         | xsltproc| libxslt-tools| ?| libxslt| libxslt| libxslt | dev-libs/libxslt
zlib, zlib-static| zlib1g-dev| zlib-devel| zlib-devel | zlib-devel| zlib-devel,zlib-static | zlib | sys-libs/zlib (USE=static-libs)

Unfortunately not all dependencies are checked by ''make config'', especially for packages.
You may encounter compile errors because you need a specific library in your system, and the only way is to search the missing library from the compiler error log and see what package contains it in your own distro.

## Examples of Package Installations

  * **Arch Linux**

```bash
pacman -S --needed subversion asciidoc bash bc binutils bzip2 fastjar flex git gcc util-linux gawk intltool zlib make cdrkit ncurses openssl patch perl-extutils-makemaker rsync sdcc unzip wget gettext libxslt boost libusb bin86 sharutils b43-fwcutter findutils
```

  * **Alpine Linux 3.7**

```bash
apk add asciidoc bash bc binutils bzip2 cdrkit coreutils diffutils findutils flex g++ gawk gcc gettext git grep intltool libxslt make ncurses-dev patch perl python2-dev tar unzip  util-linux wget zlib-dev
```

  * **Debian 7 Wheezy:**

```bashapt-get install libncurses5-dev zlib1g-dev gawk
```

  * **Debian 8 Jessie:**

```bash
sudo apt-get install build-essential libncurses5-dev gawk git subversion libssl-dev gettext unzip zlib1g-dev file python
```

  * **Debian 9.3 Stretch:**

```bash
sudo apt install build-essential libncurses5-dev gawk git subversion libssl-dev gettext zlib1g-dev
```

  * **Fedora 24 - 64Bit:**

```bash
dnf install subversion binutils bzip2 gcc gcc-c++ gawk gettext git-core flex ncurses-devel ncurses-compat-libs zlib-devel zlib-static make patch unzip perl-ExtUtils-MakeMaker perl-Thread-Queue \
 glibc glibc-devel glibc-static quilt sed sdcc intltool sharutils bison wget openssl-devel
```

  * **Fedora 26 - 64Bit:**

```bash
dnf install @c-development @development-tools @development-libs zlib-static
```

  * **openSUSE 13.2:**

```bash
zypper install asciidoc bash bc binutils bzip2 fastjar flex git-core gcc-c++ gcc util-linux gawk gtk2-devel intltool jikes zlib-devel mercurial make genisoimage ncurses-devel libopenssl-devel patch perl-ExtUtils-MakeMaker python-devel rsync ruby sdcc unzip wget gettext-tools libxslt-tools zlib-devel subversion
```

  * **openSUSE 42.3:**

```bash
zypper install patterns-openSUSE-devel_basis zlib-devel-static git-core
```

  * **Ubuntu 12.04LTS:**

```bash
sudo apt-get install build-essential subversion git-core libncurses5-dev zlib1g-dev gawk flex quilt libssl-dev xsltproc libxml-parser-perl mercurial bzr ecj cvs unzip
```

  * **Ubuntu, Kubuntu 17.10 (64-bit):**

```bash
sudo apt-get install build-essential subversion libncurses5-dev zlib1g-dev gawk gcc-multilib flex git-core gettext libssl-dev
```

  * **Centos x86-64 (some packages require EPEL):**

```bash
yum install subversion binutils bzip2 gcc gcc-c++ gawk gettext flex ncurses-devel zlib-devel zlib-static make patch unzip perl-ExtUtils-MakeMaker glibc glibc-devel glibc-static quilt ncurses-libs sed sdcc intltool sharutils bison wget git-core openssl-devel xz
```

  * **Gentoo:**

```bash
$ echo \
    app-arch/{bzip2,fastjar,sharutils,unzip,zip} \
    app-text/asciidoc dev-java/{icedtea:7,jikes,oracle-jdk-bin} \
    dev-libs/{libusb-compat,libxslt,openssl} dev-util/intltool \
    dev-vcs/{git,mercurial} net-misc/{rsync,wget} \
    net-wireless/b43-fwcutter sys-apps/{gawk,util-linux} \
    sys-devel/{bc,bin86,binutils,dev86,flex,gcc[gcj],gettext} \
    sys-libs/{ncurses,zlib} virtual/{cdrtools,perl-ExtUtils-MakeMaker} \
    x11-libs/gtk+:2 \
        | sed 's/\s/\n/g' \
            | sort \
                | sudo tee /etc/portage/sets/buildroot-prerequisites \
                    && sudo emerge -DuvNa '@buildroot-prerequisites'
```

## Distros with known issues

  * **alpine linux** uses musl as libc replacement. Some host tools fail to compile (mtd-utils, e2fsprogs). Detection possibly has to be overridden (gcc -dumpmachine outputs a result where some scripts will fail - tools/sed)

## Downloading Sources

Clone the Git repository using one of the following commands.

 :warning: Do everything as normal user, don't use root user or sudo!

 :warning: Do not download sources in a directory that has spaces in its parent folders or full path!

### Master or HEAD (main development tree)
The development branch contains the latest additions , and may have **experimental** or **unstable** code.

```bash
git clone https://github.com/Squonk42/buildroot-licheepi-zero
```

### 2018.02 branch

The "2018.02" branch contains the baseline code for version 2018.02. This branch is intended to contain **stable** code with carefully selected fixes and updates backported from the development branch.

To use this branch, you should first clone the Git repository using the **git clone** command shown above. Then move to the branch by using the **git checkout** command.

```bash
git checkout 2018.02
```

 :warning: When changing branches, it is recommended to perform a throughout scrub of your source tree by using the **make distclean** command. This ensures that your source tree does not contain any build artifacts or configuration files from previous build runs.
