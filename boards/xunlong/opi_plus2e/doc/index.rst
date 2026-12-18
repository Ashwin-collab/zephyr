.. zephyr:board:: opi_plus2e

Overview
********

The Orange Pi Plus 2E is an open-source single-board computer featuring the
Allwinner H3 quad-core ARM Cortex-A7 SoC, 2 GB of DDR3 SDRAM, and 16 GB of
onboard eMMC storage.

Hardware
********

- Allwinner H3 quad-core ARM Cortex-A7 CPU
- 2 GB DDR3 SDRAM
- 16 GB onboard eMMC flash
- MicroSD card slot
- 10/100/1000 Mbps Ethernet (RTL8211E-VB PHY)
- Onboard Wi-Fi (802.11 b/g/n)
- 3x USB 2.0 Host, 1x USB 2.0 OTG
- 40-pin GPIO expansion header
- 3-pin UART debug header (115200 8N1)

Supported Features
==================

.. zephyr:board-supported-hw::

Programming and Debugging
*************************

The Orange Pi Plus 2E boots Zephyr from DDR3 SDRAM at ``0x40000000`` via U-Boot.

Building
========

.. zephyr-app-commands::
   :zephyr-app: samples/hello_world
   :board: opi_plus2e/sun8i_h3
   :goals: build

Loading via U-Boot
==================

Copy ``build/zephyr/zephyr.bin`` to the boot partition of your SD card (or load
over TFTP), then at the U-Boot prompt run:

.. code-block:: console

   fatload mmc 0:1 0x40000000 /boot/zephyr.bin
   go 0x40000000
