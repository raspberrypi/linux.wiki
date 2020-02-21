This document tries to track the difference between downstream and mainline.

Another status page: http://elinux.org/RPi_Upstreaming


### Mainline default configs

For Raspberry Pi 1 and Zero, use `bcm2835_defconfig`

For Raspberry Pi 2, use `multi_v7_defconfig`

For Raspberry Pi 3, use `defconfig` on arm64.  Note that as of 4.8-rc1, the defconfig has not been updated to include Raspberry Pi support, so you'll need to include:

    CONFIG_ARCH_BCM2835
    CONFIG_SERIAL_8250_BCM2835AUX
    CONFIG_I2C_BCM2835
    CONFIG_BCM2835_WDT
    CONFIG_SPI_BCM2835
    CONFIG_SPI_BCM2835AUX
    CONFIG_DRM_VC4
    CONFIG_SND_BCM2835_SOC_I2S
    CONFIG_USB_DWC2_HOST
    CONFIG_DMA_BCM2835
    CONFIG_BCM2835_MBOX
    CONFIG_RASPBERRYPI_POWER
    CONFIG_RASPBERRYPI_FIRMWARE

### Downstream default configs

For Raspberry Pi 1, use bcmrpi_defconfig

For Raspberry Pi 2 and Pi 3, use bcm2709_defconfig



### ARCH_BCM2835

Downstream is now using ARCH_BCM2835 and has dropped ARCH_BCM2708 and ARCH_BCM2709.


### Device Trees

Mainline hierarchy (arm64?):
```
  bcm2835-rpi-*.dts     bcm2836-rpi-2-b.dts
             bcm2835-rpi.dtsi
    bcm2835.dtsi          bcm2836.dtsi
               bcm283x.dtsi
```

Downstream hierarchy:
```
  bcm2708-rpi*.dts    bcm2709-rpi*.dts    bcm2710-rpi*.dts
    bcm2708.dtsi        bcm2709.dtsi        bcm2710.dtsi
  bcm2708-rpi.dtsi    bcm2708-rpi.dtsi    bcm2708-rpi.dtsi
    bcm270x.dtsi        bcm270x.dtsi        bcm270x.dtsi
    bcm2835.dtsi        bcm2836.dtsi        bcm283x.dtsi
    bcm283x.dtsi        bcm283x.dtsi
```

The bootloader will choose 2835 dtb's if the kernel image is tagged in such a way using scripts/mkknlimg.


### Downstream drivers

List of downstream drivers:

- drivers/usb/host/dwc_otg  
  First commit: [Add dwc_otg driver](https://github.com/raspberrypi/linux/commit/c2eaacd30565604bbf776ca6e83c9889ea87ea74) (3.1 - 17 Jan 2012)  
  Has support for fast interrupts (FIQ). FIQ support requires some changes to the irq drivers.  
  Mainline driver (used for OTG on Pi Zero): drivers/usb/dwc2

- drivers/video/fbdev/bcm2708_fb.c  
  First commit: [bcm2708 framebuffer driver](https://github.com/raspberrypi/linux/commit/4593b68d5da44244266737c3c18da81666fa6d15) (3.1 - 17 Jan 2012)  
  Mainline counterpart: drivers/gpu/drm/vc4/  
  Downstream alternative: drivers/gpu/drm/vc4/vc4_firmware_kms.c

- drivers/char/broadcom/vcio.c  
  First commit: [Main bcm2708 linux port](https://github.com/raspberrypi/linux/commit/d5ef856b4628a4531c1627dec100eeff15e8b31e) (3.1 - 17 Jan 2012)  
  Previously in arch/arm/mach-bcm2708/

- drivers/char/broadcom/vc_mem.c  
  First commit: [Main bcm2708 linux port](https://github.com/raspberrypi/linux/commit/d5ef856b4628a4531c1627dec100eeff15e8b31e) (3.1 - 17 Jan 2012)  
  Previously in arch/arm/mach-bcm2708/  
  Helper for videocore memory access and total size allocation. Used by vcdbg.

- sound/arm/bcm2835.c  
  First commit: [First pass at alsa sound driver. Some functionality, but also some underruns](https://github.com/raspberrypi/linux/commit/6b9b2f8199f98268df15e0f8acd0d6051894ed7d) (3.1 - 26 Mar 2012)

- drivers/cpufreq/bcm2835-cpufreq.c  
  First commit: [Add cpufreq driver](https://github.com/raspberrypi/linux/commit/adae199d13754b7c0e61c14eac2a92a3a3f6afc1) (3.2 - 10 Sep 2012)  
  Upstreaming effort: [[PATCH] cpufreq: Add Broadcom BCM2835 CPU frequency control driver](http://lists.infradead.org/pipermail/linux-rpi-kernel/2015-October/002402.html)

- drivers/staging/media/lirc/lirc_rpi.c  
  First commit: [lirc: added support for RaspberryPi GPIO](https://github.com/raspberrypi/linux/commit/91abd8700cc73dff72332135c4bdf4cdf7afe2b1) (3.2 - 16 Jun 2012)

- drivers/char/broadcom/vc_cma  
  First commit: [Add missing CMA files](https://github.com/raspberrypi/linux/commit/3bc2651e30d39a37432cf932f29834b307c466c2) (3.6 - 23 Oct 2012)

- drivers/media/platform/bcm2835/bcm2835-camera.c  
  First commit: [bcm2835: add v4l2 camera device](https://github.com/raspberrypi/linux/commit/3e25927abcfdcf88b445d277eb835f0ede4fed19) (3.10 - 30 Jan 2013)

- drivers/char/broadcom/vc_sm  
  First commit: [vcsm: VideoCore shared memory service for BCM2835](https://github.com/raspberrypi/linux/commit/dbed3e8b0ebd87f903a9b568c02d2f0b7f321ee1) (3.16 - 22 Jul 2014)  
  Support for the VC shared memory on the Broadcom reference design. Uses the VCHIQ stack.

- drivers/mmc/host/bcm2835-mmc.c  
  First commit: [MMC: added alternative MMC driver](https://github.com/raspberrypi/linux/commit/26bc0bb311a773153dbc2f15e05e06cf24b656a9) (3.16 - 15 Aug 2014)

- drivers/input/joystick/rpisense-js.c  
  First commit: [Add Raspberry Pi Sense HAT support](https://github.com/raspberrypi/linux/commit/4b868fc40ef88ccfc62cb1402dbbb19b42ac1367) (4.0 - 2 Jul 2015)

- drivers/input/touchscreen/rpi-ft5406.c  
  First commit: [rpi-ft5406: Add touchscreen driver for pi LCD display](https://github.com/raspberrypi/linux/commit/94bbfc4066df94c006edec5a48fe4df6547a1b01) (4.0 - 12 May 2015)

- drivers/video/backlight/rpi_backlight.c  
  First commit: [rpi_display: add backlight driver and overlay](https://github.com/raspberrypi/linux/commit/9e6e03855c46e0873929149bbb5342db8abf1748) (4.1 - 21 Oct 2015)

- drivers/misc/bcm2835_smi.c  
  First commit: [Add SMI driver](https://github.com/raspberrypi/linux/commit/e19c303e7d54d986e0bd3e47107a83e30329c1d0) (4.1 - 5 Sep 2015)

- drivers/char/broadcom/bcm2835_smi_dev.c  
  First commit: [Add SMI driver](https://github.com/raspberrypi/linux/commit/e19c303e7d54d986e0bd3e47107a83e30329c1d0) (4.1 - 5 Sep 2015)

- drivers/mtd/nand/bcm2835_smi_nand.c  
  First commit: [Add SMI NAND driver](https://github.com/raspberrypi/linux/commit/e18dbc06778ba1cf38a88d71bd84283d217bbac9) (4.1 - 5 Sep 2015)

- drivers/char/broadcom/bcm2835-gpiomem.c  
  First commit: [Add /dev/gpiomem device for rootless user GPIO access](https://github.com/raspberrypi/linux/commit/1ee3b49a62efe1416a6b40fb5c6032288f3d2b08) (4.1 - 22 Aug 2015)

- drivers/gpio/gpio-bcm-virt.c  
  First commit: [bcm2835-virtgpio: Virtual GPIO driver](https://github.com/raspberrypi/linux/commit/e1024a4269e314d45522f24b0ac86c77675e7909) (4.1 - 23 Feb 2016)

- drivers/gpu/drm/vc4/vc4_firmware_kms.c  
  First commit: [drm/vc4: Add a mode for using the closed firmware for display.](https://github.com/raspberrypi/linux/commit/598f79fb5a7ea1a6fbd37b9849e097dd0bea70fc) (4.4 - 14 Sep 2016)

- sound/soc/bcm  
  Several Raspberry Pi I2S sound card drivers

- drivers/i2c/busses/i2c-bcm2708.c  
  Will serve as a regression testing fallback for i2c-bcm2835 during 4.9 (next LTS).

Downstream Pi1 optimization: [Improve __copy_to_user and __copy_from_user performance](https://github.com/raspberrypi/linux/commit/5fb515e14129b40fa8f3d8bf797d0a80b82fe512)


### History

This is an attempt to list **M**ainline efforts (new drivers) to support Raspberry Pi combined with **D**ownstream efforts to close in on mainline. **S**table downstream versions are also listed.

**2020**

- D: [BCM2711 - Upstream Linux 5.5 backport](https://github.com/raspberrypi/linux/pull/3385)

**2019**

- D: [BCM2711 - Upstream Linux 5.4 backport](https://github.com/raspberrypi/linux/pull/3244)

- M: [cpufreq: add driver for Raspberry Pi](https://github.com/torvalds/linux/blob/master/drivers/cpufreq/raspberrypi-cpufreq.c) (5.3)

- M: [soc: bcm: bcm2835-pm: Add support for power domains under a new binding.](https://github.com/torvalds/linux/blob/master/drivers/soc/bcm/bcm2835-power.c) (5.1)

- M: [Input: add official Raspberry Pi's touchscreen driver](https://github.com/torvalds/linux/blob/master/drivers/input/touchscreen/raspberrypi-ts.c) (5.0)

- S: [Linux 4.19](https://github.com/raspberrypi/firmware/commit/d095b96ac33de9eb4b95539cb3261f35a3c74509) ([forum post](https://www.raspberrypi.org/forums/viewtopic.php?f=29&t=224931))

**2018**

- M: [hwmon: Add support for RPi voltage sensor](https://github.com/torvalds/linux/blob/master/drivers/hwmon/raspberrypi-hwmon.c) (4.18)

- M: [gpio: raspberrypi-exp: Driver for RPi3 GPIO expander via mailbox service](https://github.com/torvalds/linux/blob/master/drivers/gpio/gpio-raspberrypi-exp.c) (4.17)

- S: [Linux 4.14](https://github.com/raspberrypi/firmware/commit/445b6a86faec72eaddb8c4386b87e385e1c338ac) ([forum post](https://www.raspberrypi.org/forums/viewtopic.php?f=29&t=197689))

- M: [drm/panel: Add support for the Raspberry Pi 7" Touchscreen](https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/panel/panel-raspberrypi-touchscreen.c) (4.15)

**2017**

- M: [thermal: bcm2835: add thermal driver for bcm2835 SoC](https://github.com/torvalds/linux/blob/master/drivers/thermal/broadcom/bcm2835_thermal.c) (4.12)

- M: [mmc: bcm2835: Add new driver for the sdhost controller](https://github.com/torvalds/linux/blob/master/drivers/mmc/host/bcm2835.c) (4.12)

- S: [Linux 4.9](https://github.com/raspberrypi/firmware/commit/4e156d57556e1c7b0fff37e088d9de1f362da6df) ([forum post](https://www.raspberrypi.org/forums/viewtopic.php?p=1117268#p1117268))

- M: [staging: bcm2835-audio: initial staging submission](https://github.com/torvalds/linux/commit/23b028c871e1131c96aa8c2bd8cc7e0d15f5efcd) (4.11)

- M: [staging: Import the BCM2835 MMAL-based V4L2 camera driver.](https://github.com/torvalds/linux/commit/7b3ad5abf027b7643b38c4006d7f4ce47a86dd3a) (4.11)


**2016**

- D: [Drop ARCH_BCM2708 and ARCH_BCM2709](https://github.com/raspberrypi/linux/pull/1717)

- D: [Use i2c-bcm2835 as default](https://github.com/raspberrypi/linux/pull/1716)

- D: [bcm270x: Convert to ARCH_MULTIPLATFORM](https://github.com/raspberrypi/linux/pull/1699)

- D: [[RFC] watchdog: bcm2835: Support setting reboot partition](https://github.com/raspberrypi/linux/pull/1668)

- D: [BCM270X_DT: Use bcm283x.dtsi, bcm2835.dtsi and bcm2836.dtsi](https://github.com/raspberrypi/linux/pull/1664)

- M: [staging: add bcm2708 vchiq driver](https://github.com/torvalds/linux/commit/71bad7f086419dc674244b91ca35a12bfa4cb597) (4.9)

- D: [rpi-4.7.y enable clock manager and modify all subsystems to use it](https://github.com/raspberrypi/linux/pull/1629)

- S: [Linux 4.4](https://github.com/raspberrypi/firmware/commit/e484afecfa0ae694965ba33ed40bb864cd8f3aa6) ([forum post](https://www.raspberrypi.org/forums/viewtopic.php?f=29&t=144087))  
     ATAGS booting is not supported anymore, Device Tree is mandatory.

- M: [serial: bcm2835: add driver for bcm2835-aux-uart](https://github.com/torvalds/linux/commit/bdc5f300958062a766518b81d5378f837149d5c1) (4.6)


**2015**

- D: [ARCH_BCM270X: Drop ATAGS support](https://github.com/raspberrypi/linux/pull/1178)

- D: [I2S: switch to bcm2835](https://github.com/raspberrypi/linux/pull/1163)

- D: [Use bcm2835-dma](https://github.com/raspberrypi/linux/pull/1153)

- D: [Enable ARCH_BCM2835 for downstream use](https://github.com/raspberrypi/linux/pull/1099)

- D: [BCM2708: Use brcm,bcm2835-system-timer](https://github.com/raspberrypi/linux/pull/1098)

- S: [Linux 4.1](https://github.com/raspberrypi/firmware/commit/b3da68379785b0e10b09fdaa8db1b6f18732be8e) ([forum post](https://www.raspberrypi.org/forums/viewtopic.php?t=117547&p=799214))

- D: [dwc_otg: Add ARCH_BCM2835 support](https://github.com/raspberrypi/linux/pull/1086)

- D: [rpi-ft5406: Use firmware API](https://github.com/raspberrypi/linux/pull/1084)

- D: [vchiq, fbdev, thermal, cpufreq: Use the new firmware API](https://github.com/raspberrypi/linux/pull/1081)

- S: [Linux 4.0](https://github.com/raspberrypi/firmware/commit/a42dd75a162471d1f78e8e8b213a974de327f07e) ([forum post](https://www.raspberrypi.org/forums/viewtopic.php?t=113753&p=778141))

- D: [Add firmware driver](https://github.com/raspberrypi/linux/pull/1037)

- D: [ARCH_BCM2835 closing in on ARCH_BCM270X](https://github.com/raspberrypi/linux/pull/1001)

- D: [Add thermal sensor support to ARCH_BCM2835](https://github.com/raspberrypi/linux/pull/995)

- D: [BCM270x: Add USB controller to Device Tree](https://github.com/raspberrypi/linux/pull/993)

- D: [BCM270x: Move vc_mem](https://github.com/raspberrypi/linux/pull/989)

- D: [device-tree: spi: make spi-bcm2835 the default spi driver and prepare for dma](https://github.com/raspberrypi/linux/pull/987)

- D: [BCM270x: Move power module](https://github.com/raspberrypi/linux/pull/980)

- D: [Add onboard sound device to Device Tree](https://github.com/raspberrypi/linux/pull/977)

- D: [Enable vchiq on ARCH_BCM2835](https://github.com/raspberrypi/linux/pull/973)

- D: [bcm2708_fb: Add ARCH_BCM2835 support](https://github.com/raspberrypi/linux/pull/970)

- D: [Make vcio (mailbox) driver available on ARCH_BCM2835](https://github.com/raspberrypi/linux/pull/949)

- D: [Use bcm2835-mmc driver on ARCH_BCM2835](https://github.com/raspberrypi/linux/pull/947)

- D: [Make legacy DMA API available on ARCH_BCM2835](https://github.com/raspberrypi/linux/pull/945)

- D: [Use Device Tree to add the bcm2835-mmc device](https://github.com/raspberrypi/linux/pull/909)

- D: [BCM2708: use pinctrl-bcm2835](https://github.com/raspberrypi/linux/pull/748)

- S: [Linux 3.18](https://github.com/raspberrypi/firmware/commit/9b068fe44503f564579a25fd849df4ec784f9d4d) ([forum post](https://www.raspberrypi.org/forums/viewtopic.php?f=29&t=97216))  
  **Device Tree** enabled kernel, ATAGS booting is also supported.

- M: [ARM: bcm2835: add rpi power domain driver](https://github.com/torvalds/linux/commit/a09cd356586d33f64cbe64ee4f5c1a7c4a6abee5) (4.5)

- M: [clk: bcm2835: Add a driver for the auxiliary peripheral clock gates](https://github.com/torvalds/linux/commit/5e63dcc74b3066659ea53aeefbee1fc1d79f4b6f) (4.5)

- M: [drm/vc4: Add KMS support for Raspberry Pi](https://github.com/torvalds/linux/commit/c8b75bca92cbf064b9fa125fc74a85994452e935) (4.4)

- M: [ARM: bcm2835: Add the Raspberry Pi firmware driver](https://github.com/torvalds/linux/commit/4e3d60656a7235b6b6e86d7ef48b0394276c35b5) (4.4)

- M: [irqchip: Add bcm2836 interrupt controller for Raspberry Pi 2](https://github.com/torvalds/linux/commit/1a15aaa998dc3b51f7f8b9a820bc7a192a0c2f76) (4.3)

- M: [mailbox: Enable BCM2835 mailbox support](https://github.com/torvalds/linux/commit/0bae6af6d704f026d4938739786e0a69d50177ca) (4.2)


**2014**

- D: [BCM2708: Add core Device Tree support](https://github.com/raspberrypi/linux/pull/634)

- D: [Migrate to the Common Clock Framework](https://github.com/raspberrypi/linux/pull/630)

- S: [Linux 3.12](https://github.com/raspberrypi/firmware/commit/81e54c47b1cb26dd3990cbc970f4ddd3614196e8)

- M: [pwm: Add BCM2835 PWM driver](https://github.com/torvalds/linux/commit/e5a06dc5ac1f686d11b11488a88a63ab12e079cb) (3.19)

- M: [ASoC: Add support for BCM2835](https://github.com/torvalds/linux/commit/c6aeb7de226dd08ad9b343fc6cbaf2ff36f69c84) (3.14)

- M: [dmaengine: Add support for BCM2835](https://github.com/torvalds/linux/commit/96286b57669073e81870e33a3e5ce476433d115f) (3.14)


**2013**

- S: [Linux 3.10](https://github.com/raspberrypi/firmware/commit/5343d029a5f2f09bd9801914eac0d4bf95cadc1f)

- M: [watchdog: Add Broadcom BCM2835 watchdog timer driver](https://github.com/torvalds/linux/commit/938d0a840d0f97b627111fd038a735f3924fd987) (3.11)

- M: [spi: add driver for BCM2835](https://github.com/torvalds/linux/commit/f8043872e79614ae9c5aaf7804e0b0ccb1932ed0) (3.10)

- M: [i2c: add bcm2835 driver](https://github.com/torvalds/linux/commit/f3b54b9a066edeac5c06e1cdcd82e1cb1224aaef) (3.9)


**2012**

- S: [Linux 3.6](https://github.com/raspberrypi/firmware/commit/d3ada6f943818eecda9a81c1091631d3971798b2)

- M: [pinctrl: add bcm2835 driver](https://github.com/torvalds/linux/commit/e1b2dc70cd5b00e17c703163a463d82354b1cc76) (3.7)

- M: [ARM: bcm2835: add interrupt controller driver](https://github.com/torvalds/linux/commit/89214f009c1d38568456dcf997d93977928fe2c3) (3.7)

- M: [ARM: bcm2835: add stub clock driver](https://github.com/torvalds/linux/commit/75fabc3f64489aa2c52eec54cd433ea269a25e05) (3.7)

- M: [ARM: bcm2835: add system timer](https://github.com/torvalds/linux/commit/ee4af5696720bb5b9de2e3b18be42089bed1e638) (3.7)

- M: [ARM: add infra-structure for BCM2835 and Raspberry Pi](https://github.com/torvalds/linux/commit/ec9653b8476bf526dde7bdefbc2be6b7aaa34db7) (3.7)

- S: [Linux 3.2](https://github.com/raspberrypi/firmware/commit/d6b950eff09093b704148a35cb0d9e1c279cf984)

- S: Linux 3.1.9. First kernel released on https://github.com/raspberrypi/firmware

- D: First downstream commit on 17 Jan 2012 in the [rpi-patches](https://github.com/raspberrypi/linux/commits/rpi-patches) branch (3.1.9)

