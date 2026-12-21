# FirstRule Go 的 Magpie 插件

将 FirstRule Go 加入 Magpie 的 Agent 页面，连接 Magpie 网关模型，并声明 MCP 和 Skills 的同步位置。实现参考 FirstRule Agent 的 Magpie 插件，针对 Go 版配置目录、命令和资源加载入口适配。

## 安装

从 GitHub 安装：

```sh
magpie plugin add github:SurTeam/FirstRule-go-magpie
```

或在 FirstRule-go 项目根目录使用 submodule：

```sh
git submodule update --init magpie-FirstRule-go
magpie plugin add ./magpie-FirstRule-go
```

## 选择启动默认模型

请使用支持 `agent.startup` 的 Magpie。在 Agents 页面找到 **FirstRule Go**，选择一个 Magpie 模型，然后重启 FirstRule Go。若从旧版插件升级，请在更新后主动选择一次模型。

例如选择 `vendor/a` 后，Magpie 会在 `settings.json` 中设置 `"defaultProvider": "magpie"` 和 `"defaultModel": "vendor/a"`。模型列表仍完整写入 `models.json`，会话中可用 `/model` 切换。显式传入 `-model` 优先于启动默认值。若所选模型已下架，请重新选择有效模型，避免启动时出现配置错误。

通过 Magpie 断开连接时，Magpie 会尝试恢复接管前的启动设置。

Magpie 通过配置文件、目录或 PATH 中的 `firstrule` 命令探测程序。若 Agent 页面没有显示它，先启动 FirstRule Go 初始化配置目录，或将 `firstrule` 加入 PATH。Windows 的命令为 `firstrule.exe`，`~` 由 Magpie 按用户主目录展开。

## 配置与资源

| 用途 | 默认路径 |
| --- | --- |
| 启动默认模型 | `~/.firstrule-go/agent/settings.json` |
| 模型列表 | `~/.firstrule-go/agent/models.json` |
| MCP | `~/.firstrule-go/agent/mcp.json` |
| Skills | `~/.firstrule-go/agent/skills/` |

MCP 使用 Claude 的 `mcpServers` 格式。MCP 和 Skills 变更后重启 FirstRule Go。模型配置可以通过重新打开 `/model` 刷新；重启也会重新加载。

使用 `FIRST_RULE_AGENT_DIR` 时，请同步修改 `agent.js` 中的 `dir`、`config`、`startup.config`、`library.mcp` 和 `library.skills`。插件默认路径不跟随该变量自动切换。

配置写入独立的 `providers.magpie`。每个模型根据 `native_endpoints` 优先选择 Responses，其次 Messages，最后 Chat Completions。OpenAI 协议使用 `gateway.v1`，缺省时从网关根地址补 `/v1`；Messages 使用 `gateway.url`。未知端点或旧版输入回退为 Messages，由网关转换。模型 ID 保留网关的原始值。

同时映射上下文窗口、输出限制、图像输入、思考档位及价格。价格从每 token 美元转换为每百万 token 美元；缺少缓存价格时填零，输入或输出价格无效时省略整个 `cost`。不表达分档计费。

生成的模型文件包含网关 key，MCP 配置也可能包含凭据，请勿提交这些运行时文件。

## 验证

无 npm 依赖，使用 Node.js 22 或更新版本：

```sh
npm test
```

手动验收时，先记录原有启动设置，在 Magpie 中依次选择两个模型，每次重启后核对默认模型和 `/model` 列表。最后断开连接，检查原有默认值是否恢复、其他设置是否保留。请勿在验收记录中粘贴密钥。
