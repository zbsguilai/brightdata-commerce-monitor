# Bright Data MCP — 多平台数据采集 Skill

本仓库的核心是 **`SKILL.md`**：一份与 **具体编辑器无关** 的 Agent 行为约定——约束「何时调用哪些 MCP 工具、输出什么结构、禁止编造字段」。  
只要宿主支持 **Bright Data MCP**（任意兼容 MCP 的 AI Agent / IDE / 自动化客户端均可），就可以把 `SKILL.md` 全文放进 **系统提示、项目说明、自定义指令**，或作为附件随对话加载。

密钥占位：**`YOUR_BRIGHTDATA_API_KEY`**，勿提交真实 Token。

---

## 本仓库包含什么

| 文件 | 说明 |
|------|------|
| **`SKILL.md`** | **主体**：工具优先级、JSON Schema、硬性规则（不绑定 Cursor） |
| **`mcp_config_example.json`** | **通用 MCP 片段**：与 [brightdata-mcp](https://github.com/brightdata/brightdata-mcp) 官方示例一致，可复制到任意支持 MCP 的客户端 |
| **`ARTICLE.md`** | 可选：对外发文用的背景说明 |
| **`.cursor/rules/`**、**`.cursor/mcp.json.example`** | **可选**：仅在选用 **Cursor** 作为宿主时有用；不是 Skill 的必要组成部分 |

---

## 注册 Bright Data

将下方替换为你的 **affiliate / promo** 专属地址后再对外发布：

```text
https://brightdata.com/cp/YOUR_REF_PARAM
```

官方参考：

- [Bright Data MCP 产品页](https://brightdata.com/products/mcp)
- [brightdata-mcp on GitHub](https://github.com/brightdata/brightdata-mcp)
- [Tools 完整列表](https://github.com/brightdata-com/brightdata-mcp/blob/main/assets/Tools.md)
- [Web Scraper API](https://brightdata.com/products/web-scraper) · [SERP API](https://brightdata.com/products/serp-api)

---

## 第一步：接入 Bright Data MCP（任意客户端）

`mcp_config_example.json` 中的 **`mcpServers`** 结构与官方 README 一致，适用于 **Claude Desktop、Cursor、VS Code MCP 插件、其它兼容 MCP 的配置界面**。按需合并进宿主的 MCP 配置文件。

要点：

1. 安装 [Node.js](https://nodejs.org/)（若使用本地 `npx @brightdata/mcp`）。
2. 将 `YOUR_BRIGHTDATA_API_KEY` 换成控制台 Token（生产环境建议环境变量注入）。
3. 可选托管 URL（免本地 `npx`），见 [官方 README](https://github.com/brightdata/brightdata-mcp)：

```text
https://mcp.brightdata.com/mcp?token=YOUR_BRIGHTDATA_API_KEY
```

4. 在宿主侧确认 MCP 列表里 **Bright Data** 已连接，再测试基础工具（如 `search_engine`）或按 `SKILL.md` 测一条 Amazon `/dp/` 链接。

---

## 第二步：启用 Skill（与宿主无关的常见做法）

| 方式 | 说明 |
|------|------|
| **系统提示 / Custom Instructions** | 将 **`SKILL.md` 全文**粘贴到 Agent 的系统提示或项目级说明 |
| **对话附件** | 若宿主支持上传 Markdown，每次会话附上 **`SKILL.md`** |
| **团队仓库规范** | 将硬性规则摘要写入 `AGENTS.md`、内部 Wiki，避免口口相传 |

Skill 的本质是 **文本约束**：不要求必须用某一种 IDE。

---

## 可选：若宿主为 Cursor

Cursor 只是众多 MCP 宿主之一，用法与其它编辑器类似：

- **MCP**：**Settings → MCP**，合并 **`mcp_config_example.json`**（或与 **`.cursor/mcp.json.example`** 内容一致）；亦可复制该片段到用户级 MCP 配置。
- **规则**：`.cursor/rules/brightdata-multi-platform.mdc` 仅在 **使用 Cursor** 时在对话里辅助提醒读取 `SKILL.md`，**不能替代** Skill 正文。
- **对话**：支持时用 **`@SKILL.md`** 显式带上指令。

不需要 Cursor 的读者可忽略 `.cursor/` 目录。

---

## `mcp_config_example.json` 字段说明

| 变量 | 说明 |
|------|------|
| `API_TOKEN` | Bright Data API Token（占位：`YOUR_BRIGHTDATA_API_KEY`） |
| `PRO_MODE` | `true` 时解锁多数 `web_data_*` 等 Pro 工具（计费以控制台为准） |
| `GROUPS` | `ecommerce`、`advanced_scraping`；扩展多平台时可加 `social`、`research` 等 |
| `POLLING_TIMEOUT` | `web_data_*` 轮询超时（秒） |

免费 Rapid 档不包含全部 `web_data_*`，详见官方 README。

---

## 许可证

示例配置与 Skill 文本可自由用于文章与私有仓库；使用 Bright Data 须遵守其服务条款。
