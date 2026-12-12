# HMA-OSS-oss-179-UID-6.0

基于 HMA-OSS 官方正式发布版 `oss-179`（tag `oss-179`，提交 `dc74590144d66f1bee5ba57a274c7b6d5b396bc9`，master 分支）重新移植 UID 增强。

## 上游 179 的主要变化（本次已全部承接）

- Play Store 隐藏逻辑改用 "X additional apps invisible" 区段。
- 不再覆盖 ADB Broadcast 检测（建议用户自行关闭 USB 调试）。
- 重写 ContentProvider 检测。
- 新增 Android 17 QPR3 Beta4 支持。
- 新增每应用额外设置项。
- Hook 框架重构：删除 `ReturnValue`，统一改为 `HookData`（`hookBefore(clazz, methodName, argumentCount) { methodName, frame, hookData -> }`），`hookData.result = x` 自动置 `replace = true`。
- 新增 `AccountManagerHook`、`SyncManagerHook`、`PmsHookPMN`、`ProcessParamsWrapper` 与 `psp_wrappers/`（Android17Q3/Android18/Base）。

## 本地 UID 增强（从 5.0 完整移植到 179 底包）

- `uid-native/` 原生层（seccomp 拦截 + UID 规则引擎 + broker）保持不变，随 NDK r30 重新编译为 `arm64-v8a.so`（1,051,824 字节）。
- `UidPolicyPublisher` 策略发布器接入 179 版 `HMAService`（9 个挂载点：init / writeConfig / writeConfigInt / handlePackageEvent×2 / writePresetCache / reloadConfigFromFile / 类尾 5 个接口实现）。
- `PmsHookTarget33` 的 `checkUidPermission` 补丁按 179 的 `HookData` 写法重写（`hookData.result = PackageManager.PERMISSION_DENIED`），并改用 179 的单参 `getPackagesForUidLocal(callerUid)`。
- `ZygoteConstants` 增加 `IPACKAGE_MANAGER_BASE_CLASS = "com.android.server.pm.IPackageManagerBase"`。
- 管理器侧 UID 界面（`UidFilterActivity`、`UidFilterStatus`、应用详情与批量配置页的 UID 开关）全部保留。
- 版本号：`versionCode = 7304900`、`versionName = HMA-OSS-oss-179-UID-6.0`。

## 构建说明

- 编译 SDK：android-37.2（`compileSdk 37` + `minorApiLevel 2`），minSdk 29，targetSdk 37。
- Gradle 9.8.0 + AGP 9.1.0 + JDK 21 + NDK r30。
- 根 `build.gradle.kts` 增加无 `.git` 环境兜底（git 命令 `runCatching` 回退）与 `local.properties` 存在性判断。

## 未移植项

- fork 中 4 个仅供旧版 `PmsHookTarget33` 使用的 stub（`IWebViewUpdateService`、`DefaultAppProvider`、`PackageManagerService`、`PermissionManagerServiceInternal`）未复制：179 已改用 `IPackageManagerBase` / `IPackageManagerImpl`，全树对这些类名的引用为 0。
- fork 对 `.github/workflows/` 的改动未采用（179 未改这些文件，本地构建不需要）。
