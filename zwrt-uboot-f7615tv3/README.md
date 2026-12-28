# zwrt-uboot 的 ZTE ZXHN F7615TV3 板级档案草稿

状态：**草稿（2026-12-28），尚未运行官方生成器、尚未编译、尚未实机 TTL 内存试跑。**
目标是给 fxfall/zwrt-uboot 增加 `f7615tv3`（ZX279133）支持，使后续刷机可以脱离 TTL。

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `tools/zwrt_zte/dts/zx279133-zte-f7615tv3.dts` | 输入设备树，来自本机 4M 分区布局补丁版（`sha256` 见下） |
| `tools/zwrt_zte/overrides/f7615tv3.json` | 单板特例覆盖：`openwrt_device` + 变体说明（`covers_variants`） |
| `board/zte/zx27913x/profiles/f7615tv3.h` | 生成的独立单板档案（草稿核心文件） |
| `arch/arm/dts/zx279133-zte-f7615tv3-uboot.dts` | 生成的 U-Boot 自身 DTS（仅串口 + NPPT 网口 + 512M 内存映射） |
| `configs/zte_f7615tv3_defconfig` | 生成的正试版配置（`BOOTDELAY=1`，`F7615TV3-UBoot>`） |
| `configs/zte_f7615tv3_probe_defconfig` | 生成的只读探针版配置（`PROBE-EDITION`，`BOOTDELAY=-2`，100% 写锁） |

生成依据：上游 `tools/zwrt_zte/zwrt_dts_to_uboot.py`（commit 时 main 分支）的发射逻辑：
按该脚本的解析规则从 4M 版 DTS 逐项推导出 board dict 后，直接调用脚本内的
`emit_one_profile_header()` / `emit_uboot_dts()` / `emit_defconfig()` 生成。
上游仓库里还没有 `f7615tv3`，所以 DTS 目录下也没有这台机器的文件。

## 关键取值（均由 DTS 推导）

| 项目 | 值 | 来源 |
| --- | --- | --- |
| SoC / 内存 | ZX279133，512 MiB DDR，secmon @ `0x9ff70000` | dtsi + DTS |
| 引导分区 | mtd1 3 MiB，Env @ `0x280000`，`STOCK_ENV_SIZE=0x20000` | OEM env 备份 |
| SPI-NAND | 2 KiB 页 / 128 KiB 擦除块，256 MiB | DTS 注释 + 本机探针 |
| 分区 fence | 可写窗口 `0x01700000..0x0ff00000`（23 MiB 偏移，fence end `0xff00000`） | `kernel`/`ubi` 用户分区 |
| 默认固件区 | kernel `0x01700000` 16 MiB；ubi `0x02700000` 216 MiB | DTS |
| bootmeta | `0x02600000`（kernel 尾部 1 MiB，无独立 bootmeta 分区） | 生成器规则 |
| 2.5G 口 | 外置 PHY @ MDIO0 addr 1，复位 GPIO16（gpio1.0）低有效，非 only-release | `&mdio0`、`phy_25g` |
| 片内千兆 | 无 `ge-port0`，port1..3 丝印 lan2..lan4 | `&direct_ge_ports` |
| 面板 LED（5） | power(5,默认亮,role0)、los(66,role2)、wan(67,role3)、wlan(68,role4)、usb(69,role6)，全低有效 | `/leds/gpio-leds` |
| 按键 | reset，GPIO0（gpio0.0），低有效 | `/keys/gpio-keys` |
| pad-cfg | `0x6c = 0x228a2890`（继承自 MV3） | `&pinctrl` |
| RO 分区（4M 布局） | u-boot、others、parameter tags 4M@0x500000、wlan 4M@0x900000、usercfg 8M@0xd00000、dbus 2M@0x1500000、bbt_reserved 1M@0xff00000 | 本机 DTS 补丁 |

`zx279133-zte-f7615tv3.dts` 的 `sha256`：
`0b760640f9f3f9659ec66adbde755ee6d9fb4938ccb62c0824668759704763f4`

## 2M / 4M 变体说明

F7615TV3 在市面上至少有两批只读分区布局：

- **4M 布局（本机）**：vid=14，电信 2024-06-11 固件，U-Boot V4.3.0P1N16；
  parameter tags 4M、wlan 4M @0x900000、usercfg @0xd00000、dbus @0x1500000。
- **2M 布局（上游当前 DTS / 其他用户）**：vid=142，OEM U-Boot 2021.01；
  parameter tags 2M、wlan 2M @0x700000、usercfg @0x900000、middle 6M @0x1100000。

两种布局的 **kernel / ubi 偏移、fence 起点终点完全相同**，差异全部位于
`0x500000..0x1700000` 的只读区内。`BOARD_RO_PART_ITEMS` 在 U-Boot 里只被
`zx_range_hits_ro_part()` 用来拒绝写入（`zx27913x_spifc_nand.c`），而该区间
本来就在 `BOARD_FENCE_START` 以下、任何写入都会先被 fence 拒绝，所以用 4M 版
RO 列表不会改变 2M 机器的可写范围与行为。运行时真正的 fence_end 仍由扫描
DTS/FDT 得到（`g_info.fence_end`），只有扫描失败才回退到
`BOARD_DTS_FENCE_END=0x0ff00000`，两版一致。

结论：**一个 `f7615tv3` slug 可以同时覆盖 2M 和 4M 两批机器**；但如果以后要让
ZWRT 主线固件也正确识别 4M 机器，仍需单独处理 ZWRT 侧 DTS（或做运行时布局探测），
那是另一个议题。

## 接入上游 / 验证步骤

在 zwrt-uboot 源码树里：

```bash
# 1. 放入 DTS 与 override
cp zwrt-uboot-f7615tv3/tools/zwrt_zte/dts/zx279133-zte-f7615tv3.dts tools/zwrt_zte/dts/
cp zwrt-uboot-f7615tv3/tools/zwrt_zte/overrides/f7615tv3.json tools/zwrt_zte/overrides/

# 2. 运行官方生成器（会重新生成 profile、select.h、Kconfig.boards、
#    U-Boot DTS、Makefile、两份 defconfig、manifest 与 OpenWrt 集成清单）
python3 tools/zwrt_zte/zwrt_dts_to_uboot.py --uboot-root .

# 3. 核对生成的 profiles/f7615tv3.h 与本草稿一致（预期无差异）
diff board/zte/zx27913x/profiles/f7615tv3.h <草稿>/board/zte/zx27913x/profiles/f7615tv3.h
```

随后即可按 README 第 4 步编译 `zte_f7615tv3_defconfig` 与
`zte_f7615tv3_probe_defconfig`，并在真机上先用**只读探针版** TTL 内存启动验证，
确认串口、网口、按键、LED 正常后再考虑 `--flash` 安装。

## 已知未验证项 / 风险

1. 本地没有 `cpp`/`dtc`，本草稿是按生成器源码手工推导后调用发射函数产出的，
   还需要在 CI（ubuntu + `device-tree-compiler`）里跑一次真生成器对拍。
2. 未编译、未在真机 TTL 内存启动；U-Boot 恢复模式下的 2.5G 口是否能起来取决于
   `ZTE ZX279051` 的 C45 识别（驱动 Kconfig 已声明支持，但本机未实测）。
3. `covers_variants` 里 2M 变体的描述来自上游 DTS 注释与其他用户反馈，未在本机复现。
4. 安装器写入的是 u-boot 分区尾部双槽（3 MiB 布局：Slot A `0x1c0000`、Slot B
   `0x220000`、配置池 `0x2a0000`，原厂 Env @0x280000 保留），与
   `zwrt-uboot` 的 3M 链式方案一致；但首次安装仍应先完成 `--flash` 前的
   备份与回滚验证。
