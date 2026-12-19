![Yongwrt for CMCC RAX3000Q / RAX3000QY](https://www.getpicion.com/wp-content/uploads/2026/12/image-9.png)

# Yongwrt for CMCC RAX3000Q / RAX3000QY

**简体中文** | [繁體中文](README.zh-TW.md) | [English](README.en.md)

中国移动 RAX3000Q / RAX3000QY(IPQ5018)的 Yongwrt 固件源码，基于 [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) openwrt-25.12 分支(上游提交 `3a0f609352e0`)。原 ImmortalWrt 说明见 [README-ImmortalWrt.md](README-ImmortalWrt.md)。

本仓库只有固件源码，不含 U-Boot。

**固件下载:<https://github.com/yongnetwork/yongwrt-cmcc_rax3000q_rax3000qy/releases/latest>**

**刷机教程:<https://www.getpicion.com/archives/8952>**

## 先看这里

这份固件只有**大分区版**(`cmcc_rax3000q-ubootmod`):原厂的 rootfs 和 rootfs_1(各 48 MiB)合成一个 96 MiB 的 rootfs。刷之前要先按教程刷入定制 U-Boot 和大分区表，**原厂分区表上不能刷**。教程里也有恢复原厂的完整步骤(已实测)。

| 项目 | 参数 |
| --- | --- |
| SoC | Qualcomm IPQ5018,2 核 Cortex-A53 |
| 内存 / 闪存 | 256 MiB / 128 MiB NAND |
| 交换芯片 | Qualcomm QCA8337 |
| 无线 | IPQ5018 2.4 GHz + QCN6122 5 GHz(ath11k) |
| 网口 | WAN + LAN1-3,全千兆 |
| 固件文件名 | `*-cmcc_rax3000q-ubootmod-*` |

## 改动

- **设备支持**:新增 `ipq5018-rax3000q.dts`(按原厂设备树核对网口、灯、按键)和大分区用的 `ipq5018-rax3000q-ubootmod.dts`,镜像定义 `cmcc_rax3000q-ubootmod`(96 MiB rootfs,单个 UBI)。
- **MAC 地址**:这台机器的 ART 开头是空的，出厂 MAC 存在 TZPARAM 分区的 UBI 卷里。新增 `cmcc-tzparam.sh` 只读取 TZPARAM,LAN、WAN(LAN+1)、2.4G、5G 的地址都和原厂一致。TZPARAM / TZBAK 不会被写入。
- **无线**:新增 `ipq-wifi-cmcc_rax3000q` 板级数据，取自原厂文件;校准数据从 ART 读取。
- **升级**:`sysupgrade` 把单个 UBI 原地写入大分区 rootfs;`fw_printenv` / `fw_setenv` 可用。
- **256 MiB 内存**:ath11k 数据通路的环形缓冲区改小;默认开启 zram 交换。
- **默认主机名**:Yongwrt。
- **内核模块源**:`CONFIG_KMODS_REPO` 选项让镜像里的 kmods 源指向自建仓库，见下文。

源码树里还有同一作者其他 qualcommax 机型(小米 AX3000 V1/V2、AX1800、AX6000、红米 AX5400、移动 MR3000D-CI 等)的改动。它们和 RAX3000Q 共用内核补丁，所以一起保留。

## 实测

已刷入闪存实测(2026-12-16):开机、WAN 和 LAN 千兆、两路无线、MAC、`fw_printenv`、U-Boot 网页刷大分区表时自动清零 BOOTCONFIG 都正常;从 Yongwrt 恢复原厂分区表、原厂固件、原厂 U-Boot 也走通了。还没测过保留配置的 `sysupgrade`。

同一位置、同一套设备、同一个测速网站，宽带约 400/45 Mbps,路由模式:

| 测速(下载 / 上传，Mbps) | Yongwrt | 原厂系统 |
| --- | --- | --- |
| 有线 | 397.67 / 50.22 | 395.52 / 48.51 |
| 5 GHz(36 信道 160 MHz) | 208.41 / 45.38 | 416.35 / 44.93 |
| 2.4 GHz(1 信道 20 MHz) | 104.75 / 44.45 | 202.55 / 45.21 |

有线和原厂一样跑满宽带，下载时路由器 CPU 占用 31-40%。无线比原厂慢：原厂的无线数据交给 NSS 处理，Yongwrt 的无线走 CPU。测试时 CPU 并没有跑满，原因还没查清。每项只测了一次，2.4G 受干扰影响大，仅供参考。

## 编译

需要 Linux 编译环境，依赖和 ImmortalWrt 官方要求相同。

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

产物在 `bin/targets/qualcommax/ipq50xx/`:

- `*-initramfs-uImage.itb`:内存启动用
- `*-squashfs-factory.ubi`:在定制 U-Boot 网页里首次刷入用
- `*-squashfs-sysupgrade.bin`:在系统里升级用

关于 `cmcc_rax3000q.diffconfig`:

- 它开了 `CONFIG_ALL_KMODS`,会把全部内核模块都编出来，耗时很长。只想要固件镜像的话，删掉这一行。
- 有几个 NSS 相关的模块编译不过，所以要加 `IGNORE_ERRORS=m` 跳过。
- `CONFIG_KMODS_REPO` 指向作者发布的内核模块源。只有内核 vermagic 完全一致的固件(`f0ff71b4…`)才能装那里的模块。自己编的固件 vermagic 一般不同，请删掉这一行，或者改成你自己的源。发布脚本是 [scripts/publish-kmods.sh](scripts/publish-kmods.sh)。

当时编译用的 feeds 版本:

| feed | 提交 |
| --- | --- |
| packages | `84bd86384928` |
| luci | `d6167ea0645c` |
| routing | `cc66db23430a` |
| telephony | `2618106d5846` |

## 默认设置

- 管理地址 `192.168.1.1`,用户 `root`,无密码
- 主机名 `Yongwrt`
- Wi-Fi 默认没有密码，刷完请先设置

## 许可

和 OpenWrt / ImmortalWrt 一样，以 GPL-2.0 发布，见 [COPYING](COPYING)。
