Welcome to the Linux wiki!

Where to get source code?
The Linux Kernel 5.10 for Faraday A600 Platform is maintained in the Git repository at github.com/FaradayA600Platform, and you can browse it online at here.
[https://github.com/FaradayA600Platform/Linux](https://github.com/FaradayA600Platform/Linux)


Toolchian
Download from: [gcc-linaro-6.5.0-2018.12-i686_aarch64-linux-gnu](gcc-linaro-6.5.0-2018.12-i686_aarch64-linux-gnu)

Where to get source code?
Toolchian
How to build the kernel image:
1. Build the kernel compile configuration:
2. Build the kernel image:
3. Generate the uImage via mkimage
4. Get the uImage and faraday-a600_trustzone.dtb from following path:
Boot the kernel image with device tree support
How to build the kernel image:
1. Build the kernel compile configuration:
### # make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- a600_defconfig

(Optional) If you want to execute trust application, please select a600_trustzone_defconfig.

(Optional) If you want to change a kernel compile configuration, you can execute a make target, such as menuconfig.

### # make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- menuconfig

2. Build the kernel image:
### # make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- --jobs=$(nproc --all)

3. Generate the uImage via mkimage
### # u-boot/tools/mkimage -A arm64 -O linux -C none -T kernel -a 0x83080000 -e 0x83080000 -n Linux-5.10 -d arch/arm64/boot/Image arch/arm64/boot/uImage

4. Get the uImage and faraday-a600_trustzone.dtb from following path:

### arch/arm64/boot/uImage

###  arch/arm64/boot/dts/faraday/faraday-a600_trustzone.dtb

Boot the kernel image with device tree support
You can boot the kernel image via u-boot, which can built by yourself and please refer to the Uboot User Guide. After downloading u-boot, uImage, and faraday-a600_trustzone.dtb to target system, use bootm to start booting.
##  "bootm <address-of-image> - <address-of-dtb>"

###  "bootm <address-of-image> - <address-of-dtb>"

