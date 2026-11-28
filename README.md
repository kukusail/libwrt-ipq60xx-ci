# LibWrt · IPQ60XX 云编译（Link NN6000 v2）

用 GitHub Actions 云编译 **满血 NSS** 的 LibWrt 固件，目标机型 **Link NN6000 v2（IPQ6000 / eMMC）**。

- 源码：[LiBwrt/LibWrt](https://github.com/LiBwrt/LibWrt)，分支 `25.12-nss`
- 内核：6.12 + NSS 固件 **11.4**（作者 README 标注的满血版本）
- 编译模板：[ZqinKing/wrt_release](https://github.com/ZqinKing/wrt_release)（本仓库是它的定制副本）

---

## 1. 怎么出固件

1. 打开仓库 **Actions** → 左侧 **Build WRT** → 右侧 **Run workflow**
2. `model` 保持默认 `link_nn6000v2_libwrt`
3. 点 **Run workflow**，等 2.5～3 小时（首次，无缓存）
4. 跑完后在该次运行页面底部 **Artifacts** 下载 `*_link_nn6000v2_libwrt.zip`

> 第二次以后有 ccache + 工具链缓存，通常 30～60 分钟。

固件产物在压缩包里的 `firmware/` 目录：

| 文件 | 用途 |
| --- | --- |
| `*link_nn6000-v2*squashfs-sysupgrade.bin` | 已在 OpenWrt 时网页升级用 |
| `*link_nn6000-v2*factory.bin` | uboot 下首次刷入用 |
| `*.manifest` | 本次固件包含的软件包清单（核对用） |

## 2. 这份配置里已经有什么

配置按 **设备配置 → 公共基础 → 配置片段** 三层叠加：

- `wrt_core/deconfig/link_nn6000v2_libwrt.config`：机型 + WiFi + 文件系统/USB + 指定服务
- `wrt_core/deconfig/common/compile_base.config`：所有机型共用（ccache、中文默认设置、iptables-nft、vantage 主题）
- `wrt_core/deconfig/fragments/nss.config`：**NSS 核心**——固件版本 11.4、1024 内存档位、`kmod-qca-nss-drv-*` 全家桶、SKB 回收、SQM-NSS

固件只保留指定内容，其余模板自带的插件都已剔除：

- **服务**：frp 客户端/服务器、OpenClash、Samba4（网络共享）、qBittorrent
- **存储**：hd-idle 硬盘休眠、block-mount、ntfs-3g / ntfs3 / exfat / vfat / ext4、USB 存储全驱动
- **网络**：IPv6（odhcp6c、odhcpd-ipv6only、luci-proto-ipv6/ppp）、防火墙
- **无线**：ath11k + `ipq-wifi-link_nn6000` 板级文件（Link-NN6000 校准数据）
- **主题**：vantage 默认，argon 已装可选

> 已移除：PassWall、AdGuard Home、MosDNS、SmartDNS、Lucky、OAF、策略路由(PBR)、网络唤醒、UPnP、VLMCSD、EasyTier、Netwiz、ttyd、DiskMan、QuickFile、自动重启、WireGuard/relay。


## 3. 后面要加东西，改哪里

**① 加几个软件包**（最常见）
编辑 `wrt_core/deconfig/link_nn6000v2_libwrt.config`，加一行：

```ini
CONFIG_PACKAGE_luci-app-xxxx=y
```

`:y` 编进固件，`:m` 编译成 ipk 包放在 `bin/packages`（不进固件）。提交后重跑 Actions 即可。

**② 临时试一组包，不想改代码**
Run workflow 时在 `add_fragments` 填片段名，例如 `add_fragments: docker_deps`；`remove_fragments: proxy` 可去掉 PassWall。

**③ 新的一组配置片段**
在 `wrt_core/deconfig/fragments/` 新建 `xxx.config`，写 Kconfig 行；然后在 `.ini` 的 `CONFIG_FRAGMENTS=` 后面追加 `,xxx`。

**④ 要拉第三方仓库/打补丁/塞运行时文件**

- 加 feed / 第三方包：`wrt_core/modules/custom_feed.sh`
- 改源码（sed/patch）：`wrt_core/modules/*_fixes.sh` 或 `wrt_core/patches/*.patch`
- 塞进固件的文件（uci-defaults、init.d、脚本）：`wrt_core/files/`

## 4. 缓存与清理

缓存 key 含 `repo_flag`（源码地址/分支）+ 运行 ID：

- 命中：`action_build/.ccache`、`staging_dir/host`、`staging_dir/toolchain-*`
- 换源码分支或大改配置会自动换 key，重新全量编译
- 磁盘快满时跑 **Cleanup Cache** 工作流清理旧缓存

## 5. 刷机提示

NN6000 v2 是 eMMC 机型，kernel 分区 6 MB：

- 首次 / 从原厂固件：uboot 网页刷 `factory.bin`
- 已在 OpenWrt：系统 → 备份/刷写固件，刷 `squashfs-sysupgrade.bin`，**不要勾选保留配置**
- 默认 LAN `192.168.1.1`

## 6. 本地编译（可选）

```bash
sudo apt install -y dos2unix libfuse-dev
sudo bash -c 'bash <(curl -sL https://build-scripts.immortalwrt.org/init_build_environment.sh)'

./build.sh link_nn6000v2_libwrt            # 完整编译
./build.sh link_nn6000v2_libwrt debug      # 只到 make defconfig，检查配置
./build.sh link_nn6000v2_libwrt config_preview  # 只看配置片段组合
```

结果收集到仓库根目录 `firmware/`。

## 7. 目录结构

```
.github/workflows/   build_wrt.yml（编译）/ release_wrt.yml / cleanup_cache.yml
build.sh             本地/CI 主入口
wrt_core/compilecfg/ 机型元信息（源码、分支、片段）
wrt_core/deconfig/   机型配置 + common/ + fragments/
wrt_core/modules/    源码修正、feeds、补丁等模块
wrt_core/patches/    上游补丁
wrt_core/files/      运行时文件（uci-defaults、init.d、sbin）
tests/               模板自带的自检脚本
```

---

致谢：[LiBwrt](https://github.com/LiBwrt) 提供 NSS 源码，[ZqinKing](https://github.com/ZqinKing/wrt_release) 提供编译模板。
