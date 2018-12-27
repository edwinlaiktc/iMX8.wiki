## Create DDR Training File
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
__Have Fun!__