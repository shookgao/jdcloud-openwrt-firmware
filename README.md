# jdcloud-openwrt-firmware

为 **京东云雅典娜 (RE-CS-02)**、**京东云亚瑟 (RE-SS-01)**、**连我 NN6000 v2** 三台
高通 IPQ6000/IPQ6010 路由器定制的 ImmortalWrt 固件云编译仓库，带 NSS 硬件加速
（无线 NAT 走 NPU，不占 CPU）。

源码使用 [VIKINGYFY/immortalwrt](https://github.com/VIKINGYFY/immortalwrt) 的 NSS 平台层
（内核 6.18，含 qca-nss-drv / ECM 与无线 NSS 卸载），三台设备由上游原生支持，
f2fs 配置持久化也是上游默认自带。

## 方案说明

- **锁定源码，不自动跟随上游。** 只手动触发编译。升级 = 先 diff 上游新提交，
  只挑 NSS/无线相关的，确认后修改 `UPSTREAM_COMMIT` 再手动触发。
- **只叠加自己的修正，其余全部用上游原味代码。** 修正项都写在 `Scripts/inject.sh`，
  编译时自动注入并自检：
  1. 网口 MAC 原厂化（上游缺少 MAC 分配，否则每次开机随机生成 MAC）
  2. argon 默认主题、青绿配色 (#009688)、加载/保存弹窗跟随主题色
  3. apk 源修正（注释掉官方源里不存在的 video feed）
  4. 启动项页面显示修正（三个 NSS 启动脚本不显示；雅典娜 athena-led 插件的
     翻译把“已启用”覆盖成“启用”）
- **每台设备单独编译。** 三台的无线板卡数据包 (BDF) 互斥（都提供 board-2.bin），
  混在一起编译会丢 BDF，刷机后无线失效。
- **编译期自检。** 产物的 manifest 必须包含本机 BDF 包和 `kmod-qca-nss-ecm`，
  缺任何一个直接判定编译失败，不让有缺陷的固件发布出去。

## 使用

1. 推送到你的 GitHub **公开**仓库（私有仓库的 Actions 时长额度不够用）
2. Actions → Build → Run workflow 手动触发。三台并行，约 45 分钟；
   更换源码基线后的第一轮约 2 小时
3. 固件在 Release 页面下载，标题形如 `ImmortalWrt-NSS v0.2.0 (87b57bf, 20261218)`
4. 已刷过 ImmortalWrt 的机器用 `*-squashfs-sysupgrade.bin` 保留配置升级；
   从原厂系统刷入用 `*-factory.bin`（需要第三方 U-Boot，教程见恩山论坛）

## 版本号

版本号写在 `.github/workflows/build.yml` 的 `FW_VERSION`，随 Release 标题发布：

- 修复 BUG：末位加 1（0.2.0 → 0.2.1）
- 增加功能：倒数第二位加 1，末位清零（0.2.1 → 0.3.0）

## 目录结构

```
.github/workflows/
  build.yml        编译流水线: 拉取锁定版本源码 → 注入修正 → 编译 → 自检 → 发 Release
  cleanup.yml      每周清理旧 Release, 只保留最近 5 个
Config/
  DEVICES.txt      平台与设备清单 (增删编译机型改这里)
  COMMON.txt       通用软件配置 (luci 中文、USB 存储文件系统、kmod-tun 等)
Scripts/
  inject.sh        注入器: 把上述四项修正打进上游源码树, 带自检
Device/
  patches/net.ins.mac.before   网口 MAC 原厂化片段 (注入 02_network 的 MAC 分配段)
```

## 常见改动

**加软件包**：编辑 `Config/COMMON.txt`，按 `.config` 格式加一行
`CONFIG_PACKAGE_名字=y`。只能用官方 feeds 里存在的包名，可在
[固件选择器](https://firmware-selector.immortalwrt.org/) 搜包名确认。
普通软件包不必编进固件，刷机后 `apk add` 即可；只有内核模块 (kmod-*) 和
少数依赖才建议编入。

**加自己的修正**：在 `Scripts/inject.sh` 里加一步，并在末尾的自检里加上对应的检查。
改完务必在本地用上游源码跑一遍注入，复核产物位置。

## 升级上游

上游有两条分支，方向不同，别选错：

| 分支 | 内容 | 现状 (2026-12) |
| --- | --- | --- |
| `main` | 高通专用，满血 NSS 驱动。本仓库走的是这条路线 | 2026-10-15 起停更 |
| `owrt`（默认分支） | 多平台通用，满血 PPE 驱动：有线走开源 PPE 驱动，无线走作者自研的小驱动 | 活跃，但没有 IPQ60xx 的测试数据 |

- **升 `main`**：改 `UPSTREAM_COMMIT` 即可，注入脚本兼容。
- **升 `owrt`**：没有 `kmod-qca-nss-ecm`，`02_network` 里的注入锚点也变了，
  需要先重写 `build.yml` 的 NSS 自检和 `inject.sh` 的 MAC 注入，并实机验证加速效果。

**关于当前锁定的提交**：`87b57bf` 已不属于上游任何分支（作者重写过历史），
上游随时可能回收它。同一提交已备份在
[shookgao/immortalwrt](https://github.com/shookgao/immortalwrt) 的 `nss-lock-87b57bf`
分支。万一 CI 在“拉取上游源码”一步报找不到提交，把 `UPSTREAM_REPO` 改成
`https://github.com/shookgao/immortalwrt` 即可继续编译。

## 排错

- **编译失败**：先看 Actions 日志卡在哪一步。
  “注入自有修正”失败，说明上游结构和注入脚本的假设不符（锚点、文件路径），
  按日志提示更新 `Scripts/inject.sh`；编译阶段失败，说明锁定版本自身有问题，
  重跑即可复现。
- **“无线板卡与 NSS 组件自检”失败**：这是故意拦下的，不要绕过。缺 BDF 会没有无线，
  缺 NSS 会失去硬件加速。
- **启动项页面**（系统 → 启动项）：“已启用”只表示**开机自启**，不等于服务当前正在运行。
  要确认实际状态，SSH 执行 `ubus call rc list`（看自启与优先级）和
  `ubus call service list '{"name":"服务名"}'`（看是否在运行）。
- **重启后配置丢失**：说明 overlay 退化成了内存文件系统，执行 `mount | grep overlay`，
  正常应看到 `/overlay` 是 f2fs。原因是缺少 `kmod-fs-f2fs` 与 `f2fs-tools`。

## 已知限制

- 雅典娜 2.5G WAN 口的驱动配置沿用上游，本仓库未单独验证协商速率
- 首次刷入属于跨系统迁移，刷机前务必确认设备已刷入第三方 U-Boot，
  以便刷失败时可以从 U-Boot Web 页面恢复
