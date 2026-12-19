![Yongwrt for CMCC RAX3000Q / RAX3000QY](https://www.getpicion.com/wp-content/uploads/2026/12/image-9.png)

# Yongwrt for CMCC RAX3000Q / RAX3000QY

[简体中文](README.md) | **繁體中文** | [English](README.en.md)

中國移動 RAX3000Q / RAX3000QY(IPQ5018)的 Yongwrt 韌體原始碼，基於 [ImmortalWrt](https://github.com/immortalwrt/immortalwrt) openwrt-25.12 分支(上游提交 `3a0f609352e0`)。原 ImmortalWrt 說明見 [README-ImmortalWrt.md](README-ImmortalWrt.md)。

本倉庫只有韌體原始碼，不含 U-Boot。

**韌體下載:<https://github.com/yongnetwork/yongwrt-cmcc_rax3000q_rax3000qy/releases/latest>**

**刷機教學:<https://www.getpicion.com/archives/8952>**

## 先看這裡

這份韌體只有**大分區版**(`cmcc_rax3000q-ubootmod`):原廠的 rootfs 和 rootfs_1(各 48 MiB)合成一個 96 MiB 的 rootfs。刷之前要先依教學刷入客製 U-Boot 和大分區表，**原廠分區表上不能刷**。教學裡也有恢復原廠的完整步驟(已實測)。

| 項目 | 規格 |
| --- | --- |
| SoC | Qualcomm IPQ5018,2 核 Cortex-A53 |
| 記憶體 / 快閃記憶體 | 256 MiB / 128 MiB NAND |
| 交換晶片 | Qualcomm QCA8337 |
| 無線 | IPQ5018 2.4 GHz + QCN6122 5 GHz(ath11k) |
| 網口 | WAN + LAN1-3,全 Gigabit |
| 韌體檔名 | `*-cmcc_rax3000q-ubootmod-*` |

## 改動

- **裝置支援**:新增 `ipq5018-rax3000q.dts`(依原廠裝置樹核對網口、燈號、按鍵)和大分區用的 `ipq5018-rax3000q-ubootmod.dts`,映像定義 `cmcc_rax3000q-ubootmod`(96 MiB rootfs,單一 UBI)。
- **MAC 位址**:這台機器的 ART 開頭是空的，出廠 MAC 存在 TZPARAM 分區的 UBI 卷裡。新增 `cmcc-tzparam.sh` 只讀取 TZPARAM,LAN、WAN(LAN+1)、2.4G、5G 的位址都和原廠一致。TZPARAM / TZBAK 不會被寫入。
- **無線**:新增 `ipq-wifi-cmcc_rax3000q` 板級資料，取自原廠檔案;校準資料從 ART 讀取。
- **升級**:`sysupgrade` 把單一 UBI 原地寫入大分區 rootfs;`fw_printenv` / `fw_setenv` 可用。
- **256 MiB 記憶體**:ath11k 資料通路的環形緩衝區改小;預設開啟 zram 交換。
- **預設主機名**:Yongwrt。
- **核心模組來源**:`CONFIG_KMODS_REPO` 選項讓映像裡的 kmods 來源指向自建倉庫，見下文。

原始碼樹裡還有同一作者其他 qualcommax 機型(小米 AX3000 V1/V2、AX1800、AX6000、紅米 AX5400、移動 MR3000D-CI 等)的改動。它們和 RAX3000Q 共用核心補丁，所以一起保留。

## 實測

已刷入快閃記憶體實測(2026-12-16):開機、WAN 和 LAN Gigabit、兩路無線、MAC、`fw_printenv`、U-Boot 網頁刷大分區表時自動清零 BOOTCONFIG 都正常;從 Yongwrt 恢復原廠分區表、原廠韌體、原廠 U-Boot 也走通了。還沒測過保留設定的 `sysupgrade`。

同一位置、同一套裝置、同一個測速網站，寬頻約 400/45 Mbps,路由模式:

| 測速(下載 / 上傳，Mbps) | Yongwrt | 原廠系統 |
| --- | --- | --- |
| 有線 | 397.67 / 50.22 | 395.52 / 48.51 |
| 5 GHz(36 頻道 160 MHz) | 208.41 / 45.38 | 416.35 / 44.93 |
| 2.4 GHz(1 頻道 20 MHz) | 104.75 / 44.45 | 202.55 / 45.21 |

有線和原廠一樣跑滿寬頻，下載時路由器 CPU 佔用 31-40%。無線比原廠慢：原廠的無線資料交給 NSS 處理，Yongwrt 的無線走 CPU。測試時 CPU 並沒有跑滿，原因還沒查清。每項只測了一次，2.4G 受干擾影響大，僅供參考。

## 編譯

需要 Linux 編譯環境，相依套件和 ImmortalWrt 官方要求相同。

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

產物在 `bin/targets/qualcommax/ipq50xx/`:

- `*-initramfs-uImage.itb`:記憶體開機用
- `*-squashfs-factory.ubi`:在客製 U-Boot 網頁裡首次刷入用
- `*-squashfs-sysupgrade.bin`:在系統內升級用

關於 `cmcc_rax3000q.diffconfig`:

- 它開了 `CONFIG_ALL_KMODS`,會把全部核心模組都編出來，耗時很長。只想要韌體映像的話，刪掉這一行。
- 有幾個 NSS 相關的模組編譯不過，所以要加 `IGNORE_ERRORS=m` 略過。
- `CONFIG_KMODS_REPO` 指向作者發布的核心模組來源。只有核心 vermagic 完全一致的韌體(`f0ff71b4…`)才能裝那裡的模組。自己編的韌體 vermagic 一般不同，請刪掉這一行，或改成你自己的來源。發布腳本是 [scripts/publish-kmods.sh](scripts/publish-kmods.sh)。

當時編譯用的 feeds 版本:

| feed | 提交 |
| --- | --- |
| packages | `84bd86384928` |
| luci | `d6167ea0645c` |
| routing | `cc66db23430a` |
| telephony | `2618106d5846` |

## 預設設定

- 管理位址 `192.168.1.1`,使用者 `root`,無密碼
- 主機名 `Yongwrt`
- Wi-Fi 預設沒有密碼，刷完請先設定

## 授權

和 OpenWrt / ImmortalWrt 一樣，以 GPL-2.0 發布，見 [COPYING](COPYING)。
