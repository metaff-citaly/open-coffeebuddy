# Open CoffeeBuddy

[English](README.md) · **简体中文**

用 AI 为你的咖啡机开发应用。通过 CoffeeBuddy MCP，应用可以读出用户机器里正在用的咖啡豆和可做的饮品，为用户准备配方，并在用户确认放好杯子后启动冲煮。

想做一个浏览器里的咖啡助手，或给桌面角色加上咖啡师技能？可以先从读出自己机器上的菜单开始。

## 从这里开始

| 我想做什么 | 入口 |
| --- | --- |
| 把咖啡机接入 AI 客户端，或在自己的应用里调用 MCP | [MCP 接入指南](docs/mcp.zh-CN.md) |
| 让支持 Skill 的 AI 助手学会选机、准备配方和跟进冲煮结果 | [Skill 中文版](skills/coffeebuddy/SKILL.zh-CN.md) · [安装文件](skills/coffeebuddy/SKILL.md) |
| 为自己的下一个应用找灵感 | [8 个 CoffeeBuddy 应用创意](docs/app-ideas.md#简体中文) |
| 浏览基于 CoffeeBuddy MCP 开发的应用 | [应用目录](apps/README.zh-CN.md) |
| 提交自己的应用 | [贡献指南](CONTRIBUTING.zh-CN.md) |

## 第一次试用

在支持远程 MCP 和 OAuth 登录的客户端中，将 `https://cmap.citaly.com/mcp` 添加为 Streamable HTTP 服务，用自己的 CoffeeBuddy 账号完成授权。然后问：

> 我绑定了哪些咖啡机？帮我看看其中一台今天能做什么。

还没有绑定机器时，可以先验证连接，再用机器上显示的六位配对码绑定。[接入步骤与工具说明](docs/mcp.zh-CN.md)

## 开源许可

本仓库中的文档、Skill 和应用代码采用 [MIT 许可证](LICENSE)。咖啡机通过 Citaly 托管的 MCP 服务连接，每位用户使用自己的 CoffeeBuddy 账号授权。
