> **Note:** The below instruction is only to build the HLOS image (Kernel and Filesystem alone). It will not build/generate the EDKII `abl.elf` file.

## 1. Set up a build host environment

1.1 Recommended Hardware for the host

- Intel Core-i7 Processor (>= 8 cores)
- at least 32GB of Memory
- at least 500GB Disk sapce
- Ubuntu 20.04 LTS 64-bit version for Yocto Project Build
- High-speed network connectivity

1.2 Installing Dependency Packages

```sh
$ sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath socat cpio python3 python3-pip python3-pexpect xz-utils debianutils iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev pylint xterm zstd liblz4-tool curl git python-is-python3
```

> **Note:** Don't use the root account to build Yocto. it might cause unpredictable errors.

 1.3 **"Google repo"** packages is required to be installed on your host

```sh
$ mkdir ~/bin (this step may not be needed if the bin folder already exists)
$ curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
$ chmod a+x ~/bin/repo
$ export PATH=${PATH}:~/bin
$ export LC_ALL="en_US.UTF-8" 
```

1.4 Setup GIT

```sh
$ git config --global user.name "Your Name"
$ git config --global user.email "Your Email"
$ git config --list
```

## 2. Fetch the source 

2.1 Create a working directory "rb5n-yocto-bsp"

```sh
$ mkdir rb5n-yocto-bsp 
$ cd rb5n-yocto-bsp
```

2.2 Download the required meta-layers

> It's recommended to use the latest branch and manifest file to build the Yocto image. [Here](https://github.com/ADLINK/adlink-manifest/tree/lec-rb5-yocto-kirkstone) you can find the available branches and manifest files.


kirkstone branch

```sh
$ repo init -u https://github.com/ADLINK/adlink-manifest -b lec-rb5-yocto-kirkstone -m lec-rb5n-yocto-kirkstone.xml
$ repo sync
$ MACHINE=lec-rb5n DISTRO=rpb-wayland source meta-adlink-qualcomm/conf/adlink-conf/adlink-rb5n-setup-release.sh
```
scarthgap branch

```sh
$ repo init -u https://github.com/ADLINK/adlink-manifest -b lec-rb5-yocto-scarthgap -m lec-rb5n-yocto-scarthgap.xml
$ repo sync
$ MACHINE=lec-rb5n DISTRO=rpb-wayland source meta-adlink-qualcomm/conf/adlink-conf/adlink-rb5n-setup-release.sh
```
2.3 Build the image

```sh
$ bitbake rpb-weston-image
```

> **Note:** Sometimes the build may fail due to the traffic/server try again after sometime

## 3. Limitations <br/>
The following interfaces will not be supported in this BSP. <br/>
- Camera
- DSI panel
- SPI0
- Audio (CODEC)