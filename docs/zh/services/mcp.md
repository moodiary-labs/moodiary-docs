# MCP 服务

在 Android 上，Moodiary 可以运行一个本地 **Model Context Protocol（MCP）** 服务（基于 Streamable HTTP），让外部 MCP 客户端读取、检索或编辑你的日记。

::: tip 仅支持 Android
本地 MCP 服务目前仅在 Android 端提供，且默认关闭。
:::

## 开启与连接

1. 进入 **设置 → 功能 → MCP 服务**，打开服务开关。
2. 复制服务地址，或点击 **复制客户端配置** 获取一份 `mcpServers` 示例 JSON。
3. 在支持 Streamable HTTP 的 MCP 客户端中添加配置：采用 `mcpServers` 格式的客户端可直接粘贴示例；若客户端使用其它结构（如 VS Code 的 `servers`），请按其格式填入服务地址与 `Authorization: Bearer <token>` 请求头。

服务地址格式为 `http://<host>:<port>/mcp`（默认端口 `8765`，可在 `1024–65535` 之间修改）。所有请求（包括本机回环访问）都需要携带 `Authorization: Bearer <token>` 请求头。

```json
{
  "mcpServers": {
    "moodiary": {
      "url": "http://127.0.0.1:8765/mcp",
      "headers": {
        "Authorization": "Bearer <你的令牌>"
      }
    }
  }
}
```

## 访问范围与安全

- **仅本机（`127.0.0.1`，默认）**：只允许同一台手机上的客户端连接。
- **局域网访问**：允许同一 Wi-Fi 下的其它设备通过手机局域网地址连接。开启后，点击 **复制客户端配置** 时可以选择复制本机或局域网配置。
- **令牌管理**：点击 **令牌** 可查看、复制或重新生成访问令牌。重新生成后旧令牌会立即失效，已连接的客户端需要换用新令牌。
- **与应用锁的关系**：应用锁仅保护应用界面；MCP 服务运行期间，即便应用已上锁，持有令牌的客户端仍可读写日记，不用时请关闭服务。

::: warning 局域网传输不加密
局域网访问使用明文 HTTP，同一网络中的其它设备可能看到令牌与日记内容。请仅在可信网络中开启局域网访问，并妥善保管令牌——持有令牌即可读写你的日记。
:::

## 后台运行

服务在应用进程存活期间保持可用。运行期间，Moodiary 会通过 Android 前台服务显示一条常驻通知（附带 **停止** 按钮），以减少系统回收后台进程的影响。

如果服务在后台容易中断，可以在 MCP 设置页的 **后台运行** 中检查通知权限与电池优化设置。

## 可用工具与提示词

本地 MCP 服务复用了应用内助手的日记工具，并补充了媒体工具与常用提示词：

- **日记**：`get_diary`、`create_diary`、`update_diary`、`delete_diary`、`search_diaries`、`get_diary_links`、`list_tags`
- **分类**：`list_categories`、`create_category`、`update_category`、`delete_category`
- **统计**：`get_stats`
- **媒体**：`list_diary_media`、`read_diary_media`（仅支持图片）、`add_diary_image`、`add_diary_attachment`
- **提示词**：`daily_review`、`summarize_period`、`find_connections`

## 使用说明

- `delete_diary` 只会将日记移入回收站，彻底删除仍需在应用内操作。
- `search_diaries` 支持关键词（`keyword`）、语义（`meaning`）与综合（`auto`）模式；语义搜索依赖本地嵌入模型，未就绪时会自动回退到关键词检索。
- 标签区分大小写，不进入全文索引，请通过 `search_diaries` 的标签过滤参数检索。
- 若 MCP 客户端与应用内已打开的编辑器同时保存同一篇日记，后一次保存会覆盖前一次。
