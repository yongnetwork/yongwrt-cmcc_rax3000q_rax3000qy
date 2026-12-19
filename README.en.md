![Yongwrt for CMCC RAX3000Q / RAX3000QY](https://www.getpicion.com/wp-content/uploads/2026/12/image-9.png)

# Yongwrt for CMCC RAX3000Q / RAX3000QY

[简体中文](README.md) | [繁體中文](README.zh-TW.md) | **English**

Yongwrt firmware source for the China Mobile (CMCC) RAX3000Q / RAX3000QY (IPQ5018), based on the [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) openwrt-25.12 branch (upstream commit `3a0f609352e0`). The original ImmortalWrt readme is in [README-ImmortalWrt.md](README-ImmortalWrt.md).

This repository holds the firmware source only. It does not include U-Boot.

**Firmware downloads: <https://github.com/yongnetwork/yongwrt-cmcc_rax3000q_rax3000qy/releases/latest>**

**Flashing guide (Chinese): <https://www.getpicion.com/archives/8952>**

## Read this first

There is only a **big-partition build** (`cmcc_rax3000q-ubootmod`): the stock rootfs and rootfs_1 (48 MiB each) are merged into one 96 MiB rootfs. Flash the custom U-Boot and the big partition table from the guide first. **It cannot be flashed on the stock partition table.** The guide also covers going back to stock (tested).

| Item | Spec |
| --- | --- |
| SoC | Qualcomm IPQ5018, 2x Cortex-A53 |
| RAM / flash | 256 MiB / 128 MiB NAND |
| Switch | Qualcomm QCA8337 |
| Wi-Fi | IPQ5018 2.4 GHz + QCN6122 5 GHz (ath11k) |
| Ports | WAN + LAN1-3, all gigabit |
| Image names | `*-cmcc_rax3000q-ubootmod-*` |

## Changes

- **Device support**: new `ipq5018-rax3000q.dts` (ports, LEDs and buttons checked against the stock device tree) and `ipq5018-rax3000q-ubootmod.dts` for the big partition table; image `cmcc_rax3000q-ubootmod` (96 MiB rootfs, one UBI).
- **MAC addresses**: on this device the start of ART is blank; the factory MAC lives in a UBI volume in the TZPARAM partition. The new `cmcc-tzparam.sh` only reads TZPARAM, and LAN, WAN (LAN+1), 2.4 GHz and 5 GHz match the stock firmware. TZPARAM / TZBAK are never written.
- **Wi-Fi**: new `ipq-wifi-cmcc_rax3000q` board data taken from the stock files; calibration data is read from ART.
- **Upgrades**: `sysupgrade` writes the single UBI in place into the big rootfs; `fw_printenv` / `fw_setenv` work.
- **256 MiB of RAM**: smaller ath11k datapath rings; zram swap on by default.
- **Default hostname**: Yongwrt.
- **Kernel module feed**: the `CONFIG_KMODS_REPO` option points the image's kmods feed at a self-hosted repository, see below.

The tree also carries the same author's changes for other qualcommax devices (Xiaomi AX3000 V1/V2, AX1800, AX6000, Redmi AX5400, CMCC MR3000D-CI and others). They share kernel patches with the RAX3000Q, so they are kept.

## Tested

Flashed and tested on the device (2026-12-16): boot, gigabit WAN and LAN, both radios, MACs, `fw_printenv`, and the U-Boot web page clearing BOOTCONFIG when it writes the big partition table. Going back from Yongwrt to the stock partition table, stock firmware and stock U-Boot also worked. A `sysupgrade` that keeps settings has not been tested yet.

Same spot, same client devices, same speed-test site, about 400/45 Mbps broadband, router mode:

| Speed test (down / up, Mbps) | Yongwrt | Stock firmware |
| --- | --- | --- |
| Wired | 397.67 / 50.22 | 395.52 / 48.51 |
| 5 GHz (channel 36, 160 MHz) | 208.41 / 45.38 | 416.35 / 44.93 |
| 2.4 GHz (channel 1, 20 MHz) | 104.75 / 44.45 | 202.55 / 45.21 |

Wired fills the line just like stock, with 31-40% router CPU during the download. Wi-Fi is slower than stock: the stock firmware hands Wi-Fi traffic to NSS, Yongwrt runs it on the CPU. The CPU was not saturated during the test, and the cause is not known yet. Each item was measured once and 2.4 GHz is sensitive to interference, so take these as rough numbers.

## Building

You need a Linux build host with the same dependencies ImmortalWrt requires.

```sh
git clone https://github.com/yongnetwork/yongwrt-cmcc_rax3000q_rax3000qy.git
cd yongwrt-cmcc_rax3000q_rax3000qy
./scripts/feeds update -a
./scripts/feeds install -a
cp cmcc_rax3000q.diffconfig .config
make defconfig
make download -j8
make -j$(nproc) IGNORE_ERRORS=m
```

Images end up in `bin/targets/qualcommax/ipq50xx/`:

- `*-initramfs-uImage.itb`: boot from RAM
- `*-squashfs-factory.ubi`: first install from the custom U-Boot web page
- `*-squashfs-sysupgrade.bin`: upgrade from a running system

About `cmcc_rax3000q.diffconfig`:

- It turns on `CONFIG_ALL_KMODS`, which builds every kernel module and takes a long time. Drop that line if you only want the images.
- A few NSS modules fail to build, which is why `IGNORE_ERRORS=m` is needed.
- `CONFIG_KMODS_REPO` points at the author's kernel module feed. Only images with the exact same kernel vermagic (`f0ff71b4…`) can install modules from it. Your own build will usually have a different vermagic: remove that line or point it at your own feed. The publishing script is [scripts/publish-kmods.sh](scripts/publish-kmods.sh).

Feed revisions used for the build:

| feed | commit |
| --- | --- |
| packages | `84bd86384928` |
| luci | `d6167ea0645c` |
| routing | `cc66db23430a` |
| telephony | `2618106d5846` |

## Defaults

- Web admin at `192.168.1.1`, user `root`, no password
- Hostname `Yongwrt`
- Wi-Fi has no password, set one after flashing

## License

GPL-2.0, as OpenWrt / ImmortalWrt, see [COPYING](COPYING).
