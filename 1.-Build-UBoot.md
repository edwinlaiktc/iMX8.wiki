## Build UBoot
Boot loader is the very first stuff for `iMX8` to boot up.
From official site of NXP, you might want to use __Yocto__ tool chain for cross compile.
However, since Ubuntu already covered cross-compile using __aarch64-linux-gnu__ library, provided by [Linaro](https://releases.linaro.org/components/toolchain/binaries/latest-5/aarch64-linux-gnu/).

### Install Requirements
Install the Ubuntu toolchain `gcc-aarch64-linux-gnu` GNU C compiler for the arm64 architecture,
since we using iMX8 arm64 platform. 
```bash
sudo apt-get install gcc-aarch64-linux-gnu
# for gcc 4.9
sudo apt-get install gcc-4.9-aarch64-linux-gnu
```

### Make Uboot
Clone UBoot source code from [codeaurora](https://source.codeaurora.org/external/imx/uboot-imx/), checkout to version which you prefer to used.<br>
In my case, I used 4.9.123 in both UBoot, mkimage and kernel.
 * __Note: There is nxp official tutorial and document using bitbucket repository (https://bitbucket.sw.nxp.com),<br> but all of them not work.__

```
git clone https://source.codeaurora.org/external/imx/uboot-imx
git checkout imx_v2017.03_4.9.123_imx8mm_ga
```
<br>
Then you can run the script I provide : __build_uboot.sh__. <br>
If you want to do it manually, fine~<br>
Here you go, make sure you use correct defconfig.

```
cd uboot-imx
export ARCH=arm64
export CROSS_COMPILE=aarch64-linux-gnu-

make distclean
# make imx8mq_evk_defconfig in my case
make <defconfig>
make -j 16
```

Now you finished UBoot build up! Eeeeeeeeeeeeeazsy, Right?<br>
Of course! but here comes the tough stuff.

1. This UBoot can't boot like UBoot of iMX6 did, it need [mkimage](https://github.com/edwinlaiktc/iMX8/wiki/Make-mkimage)!
2. If your platform is customized, or you used customized DRAM, check out [Create DDR Training File](https://github.com/edwinlaiktc/iMX8/wiki/Create-DDR-Training-File).

<br><br>
__Enjoy!__