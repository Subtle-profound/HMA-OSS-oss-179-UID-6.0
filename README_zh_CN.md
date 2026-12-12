# HMA-OSS UID（oss-179）

Fork 自 [frknkrc44/HMA-OSS](https://github.com/frknkrc44/HMA-OSS)，在其最新正式版 `oss-179`（提交 `dc74590`）基础上集成 UID 过滤。UID 过滤功能沿用上游 [Moderate-Qi/HMA-OSS-UID](https://github.com/Moderate-Qi/HMA-OSS-UID) 的实现，其 UID 组件来自 [longze777/UID-](https://github.com/longze777/UID-)。

## 刷入

从 [Releases](https://github.com/Subtle-profound/HMA-OSS-oss-179-UID-6.0/releases) 下载 `HMA-OSS-oss-179-UID-6.0.zip`，在已 Root 的设备（Magisk / KernelSU / SukiSU）中刷入并重启。应用列表隐藏、UID 过滤与管理器配置迁移包含在同一个刷入包内。

## 版本

`versionName = HMA-OSS-oss-179-UID-6.0`，`versionCode = 7304900`。

## 致谢与许可

本版本基于两个上游项目，版权与许可归各自作者所有：

- 底包上游 [HMA-OSS](https://github.com/frknkrc44/HMA-OSS) — AGPL-3.0，版权归 frknkrc44、Kr328、Vladimir Kozelkov 及原项目贡献者。
- UID 上游 [HMA-OSS-UID](https://github.com/Moderate-Qi/HMA-OSS-UID)（UID 组件来自 [longze777/UID-](https://github.com/longze777/UID-)）— 主项目修改沿用 AGPL-3.0，UID 组件为 Apache-2.0（见 `uid-native/UID-LICENSE`），Loader 为 MIT（见 `uid-native/LOADER-LICENSE`）。
- [AndroidVMTools](https://github.com/vova7878/AndroidVMTools) — MIT。

详见 [LICENSE.md](LICENSE.md)、[CREDITS.md](CREDITS.md)、[NOTICE.md](NOTICE.md)、[BUILDING.md](BUILDING.md)。
