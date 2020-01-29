# Cross compiling XEN tools on Ubuntu.

After months of struggling to find the right documentation to compile the xen tools for arm32/arm64, i decided to write one for myself, which i could regularly refer while working on xen tools. We use the **qemu-user** mode to **change root(chroot)** to arm64 root file system.


## System requirements
* Ubuntu 18.04.
* Active internet connection.
* Required packages : debootstrap, qemu-user, binfmt_support
```
sudo apt-get install binfmt-support
sudo apt-get install qemu-user-static
```

## Debootstrap to install arm64 rootfile system.
* Debootstrap includes two stages
  *  **Stage 1** - Creates the root file system for the desired architecture(arm32,arm64, etc)
  *  **Stage 2** - Configuring and initializing the freshly created file system.

* Create the root file system for required architecture
   * Creates file system for arm64 architecture
   * Uses bionic (18.04) as base.
```
user@ubuntu18:~/ mkdir -p arm64_file_system
user@ubuntu18:~/ sudo debootstrap --arch=arm64 --foreign bionic arm64_file_system
```
* Copy the qemu-aarch64-static  binary to the new root file system.
```
user@ubuntu18:~/ sudo cp -av /usr/bin/qemu-aarch64-static arm64_file_system/usr/bin
```
* Enable internet connectivity for new root file system.
```
user@ubuntu18:~/ sudo cp -av /run/systemd/resolve/stub-resolv.conf arm64_file_system/etc/resolv.conf
```
***

* Change root to new root file system
```
user@ubuntu18:~/ sudo chroot arm64_file_system
root@linux:/# 
```
* Verify that all the binaries in this file system are for arm64
```
root@linux:/# file /bin/echo 
/bin/echo: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, for GNU/Linux 3.7.0, BuildID[sha1]=2b9656164917726a4be7309f0f4b46c6363c6ede, stripped
```

* Perform the second stage debootsrap to complete the initialization and configuration
```
root@linux:/# export LANG = C
root@linux:/# /debootstrap/debootstrap --second-stage
```

## Install the necessary packages required for building xen.
```
root@linux:/# apt-get update
root@linux:/# apt-get install git perl vim
root@linux:/# apt-get install gcc python libpython2.7-dev gettext acpica-tools pyhton-dev uuid* ncurses* pkg-config libglib2.0-dev libpixman-1-dev yajl* libfdt*
```
## clone the xen source
```
root@linux:/# git clone https://xenbits.xen.org/git-http/xen.git
root@linux:/# cd xen
root@linux:/xen# 
```
## Configure the Xen 
```
root@linux:/xen# ./configure
```
## make command to build and install tools. By default, tools will be installed in /usr/local/.
```
root@linux:/xen# make install-tools
root@linux:/xen# make DESTDIR=<user_directory> install-tools <- to install in any other user directory.
```




