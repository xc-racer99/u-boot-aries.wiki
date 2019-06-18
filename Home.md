**What is it?**
Originally a port of u-boot to the SGH-T959P (Samsung Galaxy S Fascinate 4G, released by Telus in Canada), it now supports most variants of the first-gen Galaxy S devices.  The IPL/PBL/SBL are untouched and u-boot replaces the kernel (it's loaded from 0x32000000)

**How to Build?**
```
$ export ARCH=arm CROSS_COMPILE=<PATH_TO_CC>
$ make s5p_aries_defconfig
$ make -jN
```
The resulting u-boot.bin can be flashed with heimdall:
```
$ heimdall flash --KERNEL u-boot.bin
```
**Where does it load the kernel from?**
For a regular boot, it loads the kernel from offset 0x1980000 on the OneNAND (this can be changed in include/configs/s5p_aries.h).  For a recovery boot (volume up held), the kernel is loaded from offset 0x2380000.  It supports loading a uImage as well as an Android boot image, but does not support a zImage (the u-boot support for zImages on ARM is limited to no compression/gzip zImages).

To flash new kernel (so it'll be booted by u-boot in regular boot) use following command
> heimdall flash --RECOVERY uImage

**Does it fix the bootloader bug?**
Many (all?) of the first-gen Galaxy S devices have a bug in the bootloader that prevents loading newer kernels than ~v3.4 without a patch such as https://github.com/tom3q/linux/commit/af96ebcba03b607ab93bd5778301890feb038479  ~~I have no idea if this bootloader also exhibits that behaviour or not.~~ Based on a 3.10 kernel, this bug is no longer present.  Note that it may be possible to work around the bug with stock bootloaders by using https://github.com/fourkbomb/linux/commit/2a6027178ae40c1d3baa965fe21b19cbf09493ce but I haven't tested.  Additionally, it can boot https://github.com/PabloPL/linux

**Can IBL/PBL/SBL be replaced?**
Possibly, but in any event not entirely.  Have a look at https://forum.xda-developers.com/showthread.php?t=1333424 for files included the signed first-stage bootloader.  Note that you can emulate the Unbrickable mod by wiping the IBL/PBL partition.  This can be done by mapping the PBL partition in the OneNAND layout and then running erase_image on it.

**Does a client kernel need modding?**
Yes, if it is less than v3.8, it needs a backport of f0cdbdd6d8ada085199e6250cbf3b7fbe69392ac  Additionally, if you're booting an Android image, it is recommended to apply https://github.com/xc-racer99/android_kernel_samsung_aries/commit/66c71640f2bfd4911b4c95971427f48f4c4e30f8 so that the bootanimation works properly.

**BOOT modes**
* Normal boot (Power key only) - boot into last booted mode (for example boot from mmc/sdcard)
* Boot menu
* * Power key + Home - Galaxy S/Galaxy S B
* * Power key + vol up - Other
* Recovery boot
* * Power key + Vol up - Galaxy S/Galaxy S B
* * Power key + vol down - Other

**What Works?**
* Booting from OneNAND, booting from MMC
* Serial - u-boot prompt can be entered by following https://forum.xda-developers.com/showthread.php?t=1901376 I have had success with 619k and 512k resistors and a Raspberry Pi.  Note that it can be overloaded (ie transferring a kernel over serial) and cause the machine to restart/hang
* MMC
* Self-update
* ENV in OneNAND
* Mass Storage

**What Doesn't?**
* ~~I now have a bunch of new bad blocks on my device.  I don't know why, but it might be related to u-boot (more specifically, I suspect that writing to the OneNAND from U-Boot caused them, but I'm not sure...).  Update: I don't think this was related to u-boot, but rather to an unexpected power cut.  It was reversible by flashing the blocks with Odin/Heimdall and then running erase_image on the blocks Update 2: Related to using the onenand write command in u-boot. Update 3: Fixed in 88bf7bfa3ce8b417d63ba9b74441251aa85a666b Update 4: There is still something wrong...  Writing works fine, but then re-reading causes a corruption...  heimdall/erase_image method still fixes things~~ Pseudo bad blocks were caused by not erasing the OneNAND prior to writing it.  Apparently you need to.
* ~~The phone slows down and the colors are much more washed out~~ Fixed in 778e81244ab0d63f79657bd9c985007f01781cf7 and fa146066bbbbde2c91ae3ae21f918e3e972fc417