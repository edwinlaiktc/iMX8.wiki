# Make mkimage
To build a boot-able boot loader, we have to make the uboot to a __flash.bin__ binary.
To did this we have to do following step.

## Get mkimage
Clone from [CodeAurora](https://source.codeaurora.org/external/imx/imx-mkimage/).<br>
Get to your branch.<br>
```bash
git clone https://source.codeaurora.org/external/imx/imx-mkimage/
git checkout imx_4.9.123_imx8mm_ga
```


## ARM Trusted Firmware (ATF)
To build ATF, please see [ATF Tutorial]() for detail.<br>
Remind that, if you are using __Ubuntu 16.04__ just like me.<br>
I strongly skip this step, and using the binary file that provided by NXP.<br>
<br>
With Ubuntu 16.04, the is a bug confirmed by GNU, and user.<br>
That with `binutils 2.26`, you will get the error message when compiling.

Download bl31 from NXP : [BL31](https://community.nxp.com/docs/DOC-340179)
(It worked with different branches and OS)

## SC Firmware
Download firmware-imx from NXP : [firmware-imx](https://www.nxp.com/lgfiles/NMG/MAD/YOCTO/firmware-imx-7.9.bin)

```
# platform=iMX8dv / iMX8M / iMX8QM / iMX8QX
platform="iMX8M"
wget https://www.nxp.com/lgfiles/NMG/MAD/YOCTO/firmware-imx-7.9.bin
chmod +x firmware-imx-7.9.bin
./firmware-imx-7.9.bin
cp firmware-imx-7.9/firmware/hdmi/cadence/signed_hdmi_imx8m.bin         mkimage/$platform/
cp firmware-imx-7.9/firmware-imx-7.9/firmware/ddr/synopsys/lpddr4*.bin  mkimage/$platform/
```

## Copy Require File
Run my script and copy all the required files from `util` folder.<br>
Of course, if you want to did it manually, here you go : <br>
#### 1. Copy files from UBoot 
```bash
# platform=iMX8dv / iMX8M / iMX8QM / iMX8QX
platform="iMX8M"
cp uboot/tools/mkimage                     mkimage/$platform/mkimage_uboot
cp uboot/arch/arm/dts/fsl-imx8mq-evk.dtb   mkimage/$platform/
cp uboot/spl/u-boot-spl.bin                mkimage/$platform/
cp uboot/u-boot-nodtb.bin                  mkimage/$platform/
```

#### 2. Copy BL31
copy from util folder.<br>
```bash
cp util/bl31.bin mkimage/$platform/
```