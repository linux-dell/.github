## Unofficial Linux Fixes for Dell Laptops

> [!NOTE]
> Everything here is tested on **Fedora**. Other distributions are supported on a best-effort
> basis.

Notes from running Linux on Dell laptops: what works, what needed fixing, and how to undo
each fix. Each laptop has its own repository.

| Laptop | Model | Status | Dell OEM Support | Ubuntu Certified | RHEL Certified |
|---|---|---|---|---|---|
| [Dell Pro Max 16 Premium](https://github.com/linux-dell/ma16250) | MA16250 | Device owned | [Yes](https://www.dell.com/support/product-details/en-au/product/dell-pro-max-ma16250-laptop/drivers) | [Yes](https://ubuntu.com/certified/platforms/15225) | [Yes](https://catalog.redhat.com/hardware/system/detail/283917) |
| [Dell Pro Max 18 Plus](https://github.com/linux-dell/mb18250) | MB18250 | Device owned | [Yes](https://www.dell.com/support/product-details/en-au/product/dell-pro-max-mb18250-laptop/drivers) | [Yes](https://ubuntu.com/certified/platforms/15339) | [Yes](https://catalog.redhat.com/hardware/system/detail/284327) |
| [Alienware 18 Area-51](https://github.com/linux-dell/aa18250) | AA18250 | Device owned | No | No | No |
| [Dell Inspiron 15 3525 / Vostro 3525](https://github.com/linux-dell/3525) | 3525 | Device owned | [Yes](https://www.dell.com/support/product-details/en-au/product/inspiron-15-3525-laptop/drivers) | Yes ([Inspiron](https://ubuntu.com/certified/platforms/12690), [Vostro](https://ubuntu.com/certified/platforms/12685), [Vostro](https://ubuntu.com/certified/platforms/12688)) | No |

### Common guides

| Guide | Type | Covers | Tags |
|---|---|---|---|
| [Dell DW5934e](https://github.com/linux-dell/wwan-dw5934e) | WWAN Modem (5G) | Steps and scripts to work on Linux | Foxconn, Snapdragon X72, `105b:e11d`, Dell Pro Max 18 Plus |
| [Firmware setup](https://github.com/linux-dell/firmware-setup) | UEFI Firmware (BIOS) | Settings that matter for Linux | Storage mode, SATA/NVMe Operation, RAID On, AHCI/NVMe, Intel RST, VMD, Admin password, Battery charging mode |
| [Intel NPU 3720](https://github.com/linux-dell/npu-intel-3720) | NPU | Setting up and test results for Intel AI Boost of Core Ultra 200H and 200HX | Arrow Lake, `8086:7d1d`, `8086:ad1d`, OpenVINO, NPU compiler, Dell Pro Max 16 Premium, Dell Pro Max 18 Plus, Alienware 18 Area-51 |

> [!TIP]
> If you own a Dell laptop and would love to contribute, feel free to contact me by
> [opening a discussion](https://github.com/linux-dell/.github/discussions)!

> Not affiliated with or endorsed by Dell.
