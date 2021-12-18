Welcome to the iPod classic kernel wiki!

This wiki documents porting mainline Linux to the iPod classic (that is, the 6th generation iPod, or the "1st gen classic"), the first one with the metal housing.

NONE of this work would be possible without the amazing rockbox developers, particularly [
Michael Sparmann](https://github.com/Rockbox/rockbox/commit/152847977a420487d9c3728841101ef708e41373) and [
Cástor Muñoz](https://github.com/Rockbox/rockbox/commit/882921efb64218e9b8cc3a7d9c7308734f9b12f3) who did a lot of reverse engineering and porting for the device. None of the documentation for this device or the SoC is publicly available, making the rockbox sources the only documentation.

## Status

This might be out of date.

Right now the iPod boots and dumps kernel logs via the UART port on the 30-pin connector. The timer driver doesn't seem to work properly yet so the kernel gets stuck shortly after initialising the timer whilst waiting for the first tick.

In order to test / work on this project you will need a UART adapter like shown: <img src="https://raw.githubusercontent.com/ipodclassic-mainline/Resources/main/ipod-adapter-attached.png" width=600>Picture of iPod classic with UART adapter</img>

See [Building-a-UART-adapter](https://github.com/ipodclassic-mainline/kernel/wiki/Building-a-UART-adapter)

## Building

Some experience with embedded development goes a long way, but these instructions should be accessible as long as you can deal with cross compiling etc.

Before installing Linux, we have to build and install Rockbox, follow the guide here: https://www.rockbox.org/wiki/HowToCompile and build for the ipod6g. Make sure to use the fork of Rockbox from this repo which adds support for booting Linux to the bootloader: https://github.com/ipodclassic-mainline/rockbox

in rockbox source:
```bash
# Build and install GCC 4.x for rockbox (newer GCC doesn't work, sorry)
$ sudo ./tools/rockboxdev.sh # I also needed --makeflags="CXXFLAGS=-std=c++11" as GCC 4.x violates c++17
a
```
Go make a cup of tea while GCC installs to `/usr/local/bin`

### Build Rockbox

```bash
mkdir build
$ cd build
$ ../tools/configure
29
N

$ make
```
If you get an error about "lang.h not found", make sure you don't have any important changes and run `git clean -fxd` and build Rockbox again.

Once done, run `../tools/configure` again and choose `B` to build the bootloader this time, run `make` again.

### Build mks5lboot

```bash
cd rbutil/mks5lboot
make
```

## Flash the bootloader

With Rockbox, the bootloader, and the flashing tool built, reboot your iPod into DFU mode by holding the center button and menu together for ~15 seconds, it helps to run `dmesg -w` on your host so you can see when the device appears.

```
cd rbutil/mks5lboot
./mks5lboot --bl-inst ../../build/bootloader-ipod6g.ipod # you may need sudo
```