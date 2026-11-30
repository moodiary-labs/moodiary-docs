# 认识 Moodiary

**Moodiary** 是一款跨平台且完全开源的日记应用，基于 **Flutter** 与 **Rust** 构建。

写作与浏览可离线使用，无广告、不收集数据。当前提供 **Android** 与 **iOS** 版本，桌面端仍在开发中。

## 它能做什么

- **写日记**：原生 Flutter 富文本编辑器支持图文混排，可插入图片、音视频与文件附件，也支持 Markdown 快捷输入。
- **找回日记**：全文检索、分类与标签筛选、日历时间线，删除的内容先进入回收站。
- **记录生活**：选择五级心情、回看心情洞察，保存常去的地点、记录天气、在地图上回顾足迹，并可设置本地写日记提醒。
- **带走数据**：导出为 Markdown、Word、PDF 或长图，也支持整包备份与恢复。
- **多设备同步**：通过 WebDAV、S3 / MinIO 或局域网在设备间同步，可选端到端加密。
- **保护隐私**：应用锁（密码 + 生物识别）、加密同步、本地存储。
- **智能助手与 MCP**：连接 OpenAI / Anthropic 兼容供应商（不需要时也可隐藏入口），语义搜索下载模型后可离线使用；Android 版支持开启本地 MCP 服务。

## 设计理念

- **数据属于你**：写作与浏览可离线使用，联网功能直接连接相应服务，见[安全与隐私](./privacy)。
- **默认黑白**：Moodiary 默认使用一套灰度（黑白）配色，安静、克制，把注意力还给文字；你也可以切换为跟随系统动态取色或自定义强调色。
- **原生性能**：图像处理、加解密、同步、分词等重负载由 Rust 原生库承担，界面依然流畅。

## 当前版本

最新发布版本为 **2.10.0**。本次更新重构了原生 Flutter 编辑器并取消独立标题栏，新增可跨设备同步的标签、本地写日记提醒、Android 本地 MCP 服务、隐藏助手开关、下拉同步、附件库文件查看及地点合并等功能。详见[发布说明](https://github.com/ZhuJHua/moodiary/releases/tag/v2.10.0)与[更新日志](https://github.com/ZhuJHua/moodiary/blob/develop/CHANGELOG.md)。

## 参与进来

Moodiary 的发展离不开社区。无论是提交 Bug、提出功能建议、翻译文案、撰写文档还是贡献代码，都欢迎你加入：

- 在 [GitHub Issues](https://github.com/ZhuJHua/moodiary/issues) 反馈问题或提出建议
- 阅读 [开发者文档](../dev/) 了解如何搭建环境并提交代码
- 在 [Telegram 群组](https://t.me/openmoodiary) 或 QQ 群（760014526）参与讨论

如果 Moodiary 对你有帮助，也可以[请作者吃个三明治](https://github.com/ZhuJHua/moodiary#-sponsor)。
