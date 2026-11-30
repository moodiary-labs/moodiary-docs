# 编码约定

这些约定让 30 多个包在长期演进中保持一致。提 PR 前请过一遍。

## 分层与导入

- 遵守 `foundation → core → feature_base → feature → apps` 的方向，`tool/check_layers.dart` 会拦截违规；
- Material API 经由 `package:mui/mui.dart` 导出的 `material_ui` 使用；除 picker 兼容层外，不直接导入 `package:flutter/material.dart`；
- `mui` 是 Material 的补充而非替代：Material 够用就直接用，不够才往 `mui` 加（带 `M` 前缀）；
- 主题的唯一构造点是 `mui` 的 `buildMuiTheme()`，取值走 `ColorScheme` / `TextTheme` 与 `MuiTokens`。

## Barrel 导出与可见性

- 包的 barrel 使用**裸 export**（不写 `show`）；
- 不想共享的符号加 `_` 前缀；
- 包内要用、对外不该暴露的加 `@internal`，并在 barrel 上 `hide`；
- 只有测试使用的加 `@visibleForTesting`；
- `show` 仅保留给确实裁不掉的场景（FRB 生成物、第三方重导出、picker 皮肤）。

## 依赖注入与状态管理：Riverpod 3

- 使用生成的 `@riverpod` / `@Riverpod` provider 管理依赖注入与状态；
- `mobile/lib/main.dart` 挂载全仓唯一的 `ProviderScope(retry: (_, _) => null, overrides: buildMobilePortOverrides())`；
- 共享包声明未实现的 keepAlive 端口 provider（如文件选择、HEIF 解码、通知权限、分享、视频播放等），在 `mobile/lib/app/di/overrides.dart` 中绑定移动端实现；
- 进程级门面（如 `AppLogger`、`PlatformService`、`KVStore` / `SecureKVStore`、`Fast*Runtime`、`LegacyDatabaseGuard`）保持在 Riverpod 之外；
- `tool/check_layers.dart` 禁止在生产 `lib/` 中手动构造 `ProviderContainer` / `UncontrolledProviderScope`；
- 修改 provider 定义后运行 `fvm dart tool/task.dart build-runner`，并将生成文件一并提交。

## 路由：go_router + extra

- 路由类统一放在 `moodiary_router`，每个路由持有 `location` 与 `params`；
- 应用不面向 Web，因此**不使用路径或查询参数**，参数通过 `extra` 以 snake_case 键传递；
- `params` 只放 JSON 标量（id、bool 等），对象会被快照化导致状态恢复时过期；
- 每个页面提供 `factory X.fromRoute(GoRouterState)`。

## 国际化：slang

- 文案使用 `context.l10n.xxx`（随语言切换刷新）；服务与回调用顶层 `l10n.xxx`；
- 参数使用命名参数，键名完整写出，不要起局部别名（会让 analyzer 误判为死键）;
- 应用文案位于 `i18n/flutter`，mui 文案位于它自己的 `lib/src/i18n`；修改 `*.i18n.json` 后运行 `fvm dart tool/task.dart i18n`，生成文件需要提交；
- 面向模型的文本（提示词、工具描述）硬编码英文，不进入 i18n；
- `mui` 自带一套独立的 slang 输出（`context.muiL10n`）。

## KV 存储

- `IKVStorage.set / remove / clear` 是同步的，返回 `void`；
- Key 只支持 `int / bool / double / String / List<String>`；
- 组件通过 `moodiary_storage` 的 `kvValueProvider(key)` 或 `kvValueOrProvider(key, fallback)` 监听普通键；密钥（PIN、API Key）存 `MoodiarySecureKVs`，在组件中通过 `secretKvProvider(key)` 读取并在写入后 invalidate；
- 应用锁密码一律走 `AppLockPin`，不要直接读写 `password`。

## Rust 与原生库

- 每个原生包拥有自己的 crate、原生库、build hook、`rust-toolchain.toml` 与 `Cargo.lock`；
- **不使用** `[workspace.dependencies]`，相同 crate 在各包内分别钉版本，`tool/check_generated.dart` 会校验一致性；
- 修改 `rust/src/api` 后必须运行 `fvm dart tool/task.dart gen-rust`；
- 不透明句柄（如 `CancelToken`）不能跨 `.so` 边界，每个库各自构造，且必须先初始化对应库的运行时；
- 按包使用运行时入口：图片在启动时调用 `FastImageRuntime.init()`，其它运行时使用 `ensureInitialized()`（crypto 门面会自行初始化）；
- 自有 Kotlin / Swift 集成通过 `moodiary_native` 的 Pigeon API，运行 `fvm dart tool/task.dart pigeon` 重新生成；
- 新增 iOS 原生 framework 时需要覆盖隐私清单：检查 `mobile/ios/scripts/embed_framework_privacy_manifests.sh` 与 `mobile/ios/PrivacyManifests/`（`fast*` framework 使用 `rust.xcprivacy`）。

## 提交与版本

- 提交信息与 PR 标题遵循 [Conventional Commits](https://www.conventionalcommits.org/zh-hans/)，用于为 PR 自动打标签和生成 CHANGELOG；
- 不希望进入 CHANGELOG 的改动，可在提交正文写 `Changelog: skip`，或使用会被跳过的 scope（`chore(deps|readme|pr|pull)`），精确规则见 `cliff.toml`；
- 依赖版本保持钉定，包括根 `pubspec.yaml` 中的 melos；跨原生包的共享版本需一致。
