# 仓库结构与分层

Moodiary 采用 **分层 pub workspace monorepo**：根目录的 `pubspec.yaml` 只负责协调 workspace 与 Melos，应用本体在 `mobile/`，共享代码在 `packages/` 下按依赖方向分为四层。

## 顶层结构

```
moodiary/
├── tool/          # 任务运行器、分层与生成物检查
├── mobile/        # Flutter 应用（pub 名 moodiary_mobile，Android + iOS）
│   └── lib/
│       ├── app/   # 组合层：DI、路由、壳、生命周期、设置
│       └── main.dart
├── packages/
│   ├── foundation/    # 第 1 层：公共原语与原生库
│   ├── core/          # 第 2 层：领域无关的基础设施
│   ├── feature_base/  # 第 3 层：可复用的领域基础
│   └── feature/       # 第 4 层：彼此独立的功能模块
└── pubspec.yaml       # workspace + Melos 配置，没有应用代码
```

## 四个依赖层

依赖方向严格为 `foundation → core → feature_base → feature → apps`：

### foundation

公共原语层，不依赖其它内部包；六个 `fast_*` 包共用 `rust_hook` 构建包是例外。

| 包 | 职责 |
| --- | --- |
| `moodiary_lint` | 共享 analyzer 规则 |
| `moodiary_logging` | 日志；磁盘路径由组合根注入 |
| `moodiary_utils` | 纯工具函数与平台无关辅助 |
| `mui` | 设计系统，`material_ui` 的补充 |
| `flutter_tiptap` | 兼容 TipTap JSON 的原生 Flutter 富文本编辑器 |
| `fast_core` | HTTP 客户端/服务端、WebDAV/S3 同步、LLM、图布局 |
| `fast_image` | 图片管线（缩略图、区域解码、平铺查看） |
| `fast_press` | 排版导出为 PDF / DOCX |
| `fast_tokenizer` | jieba + HF tokenizer 分词 |
| `fast_crypto` | AES-256-GCM + Argon2id |
| `fast_zip` | 压缩与解压（支持条目级 AES） |
| `rust_hook` | 六个 Rust 包共用的构建钩子 |

### core

领域无关的基础设施，按层内梯级单向依赖（只能依赖更靠前的梯级）：

- **第 0 级**：`moodiary_i18n`（slang 文案与查找入口）、`moodiary_router`（基于 `go_router` 的类型化路由）、`moodiary_native`（Kotlin / Swift 集成的 Pigeon API）、`moodiary_http`、`moodiary_storage`（MMKV 与安全 KV）
- **第 1 级**：`moodiary_platform`（目录、生物识别、网络状态、单次定位、设备信息）
- **第 2 级**：`moodiary_files`（文件布局、媒体管线与文件选择端口）
- **第 3 级**：`moodiary_theme`（配色、字体、`ThemeData`）、`moodiary_ml`（基于 ONNX Runtime 的端侧 ML）

**core 不认识任何领域类型**（`Diary`、`Category`、`Font` 都不在这一层）。

### feature_base

可复用的领域基础，同样按层内梯级单向依赖：

- **第 0 级**：`moodiary_models`（Freezed 领域模型与 DTO）、`moodiary_content`（日记文档与媒体标记转换）
- **第 1 级**：`moodiary_data`（drift SQLite 数据库、仓库、控制器）
- **第 2 级**：`moodiary_components`、`moodiary_migration`（旧版本一次性迁移与滞留旧数据保护）、`moodiary_preferences`、`moodiary_semantic`（语义索引与分块）
- **第 3 级**：`moodiary_tools`（应用内助手与本地 MCP 共用的日记工具）、`moodiary_editor`（原生编辑器、自动保存、工具栏与元数据栏）

### feature

彼此**互不引用**的功能包：`moodiary_diary`、`moodiary_sync`、`moodiary_export`、`moodiary_assistant`、`moodiary_media`、`moodiary_lock`、`moodiary_mcp`、`moodiary_reminder`。

跨功能组合统一放在 `mobile/lib/app` 中完成（移动端媒体选择器也在 `mobile/lib/app/picker/`，共享包通过端口消费）。

## 分层是如何强制的

pub 只能保证无环，无法保证方向。`tool/check_layers.dart` 以 `tool/layer_baseline.txt` 为基线做静态检查，会拒绝：

- 下层依赖上层；
- 不符合 `core` / `feature_base` 层内梯级顺序或共享 Rust 钩子例外的同层依赖；
- 业务代码直接 import `material`（必须经由 `package:mui/mui.dart`）；
- 在生产 `lib/` 中手动构造 `ProviderContainer` 或 `UncontrolledProviderScope`。

PR 路径影响 Dart job 时，CI 会运行该检查。

## 应用组合与原生代码

`mobile/lib` 包含 `app/`、生成资源 `gen/` 与 `main.dart`。共享领域及功能代码放在 `packages/`；组合根在 `mobile/lib/main.dart` 中挂载单个 Riverpod 3 `ProviderScope`，通过 `mobile/lib/app/di/overrides.dart` 绑定移动端端口实现，并装配路由。

自有 Kotlin / Swift 集成集中在 `moodiary_native`，通过 Pigeon 调用。`fast_core` 分别暴露 HTTP、同步、LLM、图布局门面，归属由 `tool/check_layers.dart` 定义。数据库通过外部 `sqlite3_simple` 与 `sqlite3_vec` 包实现全文和向量检索。

## 放代码的原则

- **feature 之间不互相引用**。需要共享的逻辑下沉一层；
- 跨功能的组合逻辑写进 `mobile/lib/app`；
- 新增第三方依赖时，优先放进它所属的那一层的包，而不是 `mobile/`。
