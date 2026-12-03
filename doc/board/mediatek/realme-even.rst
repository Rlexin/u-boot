.. SPDX-License-Identifier: GPL-2.0+

Realme C25s (MT6768, board ``even``)
====================================

Supported devices and boards
----------------------------

=============== ============================================
Name            Description
=============== ============================================
Realme C25s     RMX3195 / RMX3197, MT6768/MT6769, 4 GiB RAM
=============== ============================================

The internal board name is ``even``; the bootloader reports project IDs
``2167A`` .. ``2167D`` (``ro.boot.prjname``).  The stock DTBO in the
provided firmware identifies the board as project ``2167C``.

U-Boot runs as a second stage: the stock MediaTek ``lk`` loads it from the
``recovery`` (or ``boot``) partition and hands over its own FDT with the real
memory map and reserved regions.  ``CONFIG_SAVE_PREV_BL_FDT_ADDR`` copies
those regions into the Linux DTB, so no memory size is hard-coded here.

Build
-----

.. code-block:: bash

    make even_defconfig
    make CROSS_COMPILE=aarch64-linux-gnu-

This produces ``u-boot.bin`` plus ``arch/arm/dts/mt6768-realme-even.dtb``.

The kernel side is ``mt6768-realme-even.dts`` in the
``mt6768-mainline/linux`` fork::

    make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- \
        arch/arm64/boot/dts/mediatek/mt6768-realme-even.dtb

Booting
-------

Put ``u-boot.bin`` in the *kernel* slot of a stock ``boot.img`` (gzipped, as
``lk`` expects) and put the mainline ``Image`` + DTB in the *ramdisk* slot.
The device then needs no storage driver: U-Boot ``booti``s the payload
directly.  An AVB hash footer is mandatory.

The packing scripts and the flashing runbook are maintained in
`mt6768-mainline-notes <https://github.com/hataketsu/mt6768-mainline-notes>`_
(``scripts/pack-uboot-payload.py``, ``scripts/check-uboot-in-img.py``,
``scripts/uboot-cycle.sh``).

Typical first boot::

    fastboot flash recovery boot-uboot.img
    fastboot reboot recovery

Serial console is ``uart0`` at 921600 8n1.  The USB gadget also exposes ACM
(``do_usbacm`` in the bootmenu) and fastboot.

Environment
-----------

``CONFIG_ENV_IS_NOWHERE`` is intentional.  The Merlin port stores its
environment in the ``dtbo`` partition, which would destroy the stock DTBO
needed by Android on slot A.  Use the compiled-in defaults until a safe
environment partition is chosen.

Status
------

Verified by building:

* U-Boot and its DTB.
* The Linux board DTB.

Not yet wired to mainline drivers (the stock DTBO only names vendor drivers):

* Display: HX83112B panel, 720x1600.
* Touch: Goodix GT9886 on i2c0 0x5d, or ILI9881H/ILI9882N/HX83102D/NT36525B/
  FT8006S on SPI2 depending on the panel batch.
* Light sensor STK33502 on i2c0 0x46, NFC PN557, fingerprint.
* Primary charger BQ2589x on i2c5 0x6a.  The RT9471 on i2c7 0x53 is
  described and works the same way as on the Realme C3 port.

Because no panel driver is enabled, ``stdout`` is serial only; there is no
U-Boot console on the phone display yet.
