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
2. If your platform is customized, or you used customized DRAM, you will need following information.

## Tuning DRAM parameter
Just like iMX6, in `board/` folder, we can change or tuning DRAM parameters ourself,<br>
With official DDR stress tool, we can create 2 files, `ddr_init.c` and `ddrphy_train.c`<br>
which __already__ existed in `uboot/board/freescale/imx8mq_evk/ddr`, <br>
change the DRAM parameter and do some optimization.

### DDR Stress Tool (Windows 7/8/10)
 * Download : [i.MX8MSCALE DDR Tool Release](https://community.nxp.com/docs/DOC-340179)
 * Make sure you got driver : [CP210x USB to UART Bridge VCP Drivers](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers)

#### 1. Setup Hardware
Setup the board, and connect both debug port and typeC to your computer.
![board](https://user-images.githubusercontent.com/27261252/50417040-cbc2cc80-085e-11e9-836c-5fd4b3c7ca57.png)

<br>
Setup boot mode pin to __SerialDownloader__ mode, <br>
and switch boot device to SD card (None eMMC)

![bootmode](https://user-images.githubusercontent.com/27261252/50417139-8652cf00-085f-11e9-95a9-412ac79e5719.JPG)
![bootdev](https://user-images.githubusercontent.com/27261252/50417138-85ba3880-085f-11e9-9694-2f4b782ab31f.JPG)

#### 2. Connect and Load DDR Script
Press __Search__ button to refresh comport list, and press __Connect__ button to link to your board.<br>
Load DDR Script that you created or customized.<br>
Here I used sample script provide by NXP.<br>
![load](https://user-images.githubusercontent.com/27261252/50417291-83a4a980-0860-11e9-89a3-7f89bdc854bc.JPG)

#### 3. Download, Calibration and Gen Code
Press __Download__ button to write the register to the iMX8 board.<br>
![download](https://user-images.githubusercontent.com/27261252/50417550-1bef5e00-0862-11e9-8322-f8a8c3bfb005.JPG)
<br>
Press __Calibration__ button to training the DRAM.<br>
![cal](https://user-images.githubusercontent.com/27261252/50417549-1bef5e00-0862-11e9-80f7-19c4036e6ac3.JPG)
<br>
If Calibration passed, Gen code button will be available.<br>
Press __Gen Code__ button to create `ddr_init.c` and `ddrphy_train.c` files<br>
![files](https://user-images.githubusercontent.com/27261252/50417551-1bef5e00-0862-11e9-81a1-9160d20c6b09.JPG)

#### 4. Replace DDR source code
Replace `ddr_init.c` and `ddrphy_train.c` in `uboot/board/freescale/imx8mq_evk/ddr`
and make uboot with new parameter!
<br><br>
__Enjoy!__