# CoffeeBuddy MCP 接入指南

[English](mcp.md) · **简体中文**

CoffeeBuddy 通过 Model Context Protocol（MCP）向应用提供账号下的咖啡机、菜单和设备操作。你可以先用现成的 AI 客户端验证连接，再把同一套工具接入自己的应用。

## 连接客户端

在客户端的 MCP 设置中添加一个远程服务。

| 设置项 | 值 |
| --- | --- |
| 服务名称 | `coffeebuddy`（本地名称，可自定） |
| 服务地址 | `https://cmap.citaly.com/mcp` |
| 传输方式 | Streamable HTTP |
| 授权方式 | OAuth，使用本人的 CoffeeBuddy 账号登录 |

以 Codex CLI 为例，运行：

```sh
codex mcp add coffeebuddy --url https://cmap.citaly.com/mcp
```

跟随浏览器提示登录并确认授权。如果已经添加了服务、仍需登录，可运行 `codex mcp login coffeebuddy`。使用支持 Skill 的客户端时，也可以按客户端的安装方式导入 [CoffeeBuddy Skill 安装文件](../skills/coffeebuddy/SKILL.md)。[阅读 Skill 中文版](../skills/coffeebuddy/SKILL.zh-CN.md)

## 验证第一次调用

1. 让助手“列出我绑定的咖啡机”，对应的 MCP 工具是 `list_devices`，参数为 `{}`。返回的 `data.devices` 是当前账号的设备列表；空数组也表示查询成功。
2. 如果有多台机器，请用户选定一台。将它的 `device_id` 传给 `get_device_context`，即可读取机器状态、当前咖啡豆和菜单。可做的饮品位于 `data.current_bean.recipes`，其 `availability` 为 `available`。尚未设置豆子时，`current_bean` 为 `null`。
3. 如果设备列表为空且用户要绑定机器，请用户打开机器上的账号配对页面，将显示的六位码作为字符串传给 `bind_device`，同时传入新生成的 UUID 作为 `idempotency_key`。绑定成功后，用返回的 `device_id` 查询菜单。

## 在自己的应用中接入

使用支持 Streamable HTTP 和 OAuth 的 MCP 客户端 SDK。以服务地址为 OAuth `resource`，通过服务发现获取授权端点，使用授权码流程与 PKCE S256，让每个用户在浏览器中登录。需要动态注册的客户端可从授权服务器元数据读取 `registration_endpoint`。[受保护资源元数据](https://cmap.citaly.com/.well-known/oauth-protected-resource/mcp) · [授权服务器元数据](https://cmap.citaly.com/.well-known/oauth-authorization-server)

完成 MCP 初始化后，用 `tools/list` 获取工具及其参数定义。下面是只读查询的 `tools/call` 参数，可以作为第一条请求：

```json
{
  "name": "list_devices",
  "arguments": {}
}
```

从工具结果的 `structuredContent` 读取业务响应。成功时返回 `ok: true` 和 `data`，业务错误返回 `ok: false`、`error` 和 `message`。

### 工具与权限

| 需要的 OAuth scope | 工具 | 功能 |
| --- | --- | --- |
| `devices:read` | `list_devices`、`get_device_context` | 列出机器，查询状态、能力、豆子和菜单 |
| `devices:read` | `get_command_result`、`get_after_sales` | 查询本客户端提交的设备命令或品牌售后信息 |
| `devices:read` + `devices:bind` | `bind_device` | 用配对码绑定机器 |
| `devices:read` + `devices:control` | `prepare_brew`、`start_brew`、`stop_brew` | 准备配方、启动或停止冲煮 |
| `devices:read` + `devices:control` | `set_power`、`manage_wakeup_schedule`、`rename_device` | 待机或唤醒、管理定时唤醒、修改个人设备昵称 |

只展示菜单的应用可只申请 `devices:read`。已有用户需要新增绑定或控制权限时，重新发起 OAuth 授权，请用户确认所需权限。

### 从菜单制作一杯咖啡

1. 从目标机器的菜单中选出可用的 `recipe_key`。调用 `prepare_brew`，传入 `device_id`、`recipe_key` 和新生成的 `idempotency_key`。它会返回固定的配方提案，机器此时尚未启动。
2. 向用户展示机器名和返回的配方摘要。等用户确认杯子已放好并要求开始，再用 `proposal_id` 和一个新的 `idempotency_key` 调用 `start_brew`。
3. 收到提交回执后，向用户显示“已提交”。用 `device_id` 和回执中的 `msg_id` 调用 `get_command_result`。收到这杯咖啡自身的设备完成回执（`device_ack_status=completed`）后，再显示“制作完成”。

提交启动、停止或电源操作前，保存目标 `device_id` 和本次 `idempotency_key`。如果提交时断线，用这两个原始值查询 `get_command_result`，最多查询三次。仍无结果时保留原键，告知用户结果待确认，避免重复下发命令。

用户要求停止某一杯时，将该杯启动命令的 `msg_id` 作为 `stop_brew` 的 `ref_msg_id`。定时功能用于唤醒和预热；冲煮仍需用户当次确认。
