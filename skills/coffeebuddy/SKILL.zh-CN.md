---
name: coffeebuddy
description: 使用 CoffeeBuddy 配对咖啡机、查看豆子或菜单、制作或停止饮品、管理电源或定时唤醒，也可查询设备售后信息。通用咖啡问题直接回答。
---

# CoffeeBuddy

[English](SKILL.md) · **简体中文**

## 连接

在客户端工具列表中找到 CoffeeBuddy。如果尚未配置，在用户授权后将 `https://cmap.citaly.com/mcp` 添加为使用 OAuth 的 Streamable HTTP 服务，或引导用户完成配置。已有连接需要登录或追加授权时，打开该连接的 OAuth 授权流程。

## 选择或配对咖啡机

调用 `list_devices`，按用户指定的名称匹配机器。用户没有指定时，如果只有一台就使用该机器，有多台则请用户选择。目标机器离线时，告知用户。

如果列表为空，询问用户是否要配对。请用户提供机器账号配对页面上的六位码。调用 `bind_device`，用返回的 `device_id` 继续处理用户原来的请求。若绑定结果未确认，使用原配对码和原幂等键，设置 `lookup_only=true` 查询。

## 冲煮与结果反馈

1. 用 `get_device_context` 查看当前菜单和机器能力。用户询问菜单时，列出可做的饮品。用户点单时，使用可用的 `recipe_key` 或机器支持的自定义 `recipe` 调用 `prepare_brew`。
2. 展示机器名称（或 ID）和返回的配方摘要。等用户确认杯子已经放好，并明确要求开始，再使用 `proposal_id` 和新生成的 `idempotency_key` 调用 `start_brew`。
3. 收到首次提交回执时，告知用户“已提交”。使用 `get_command_result` 查询进度。机器确认这杯咖啡制作完成后，再告知用户“制作完成”。

启动、停止或操作电源前，保存设备 ID 和本次请求的幂等键。若提交结果不确定，使用这两个值调用 `get_command_result`，最多查询三次。仍无结果时，告知用户提交结果待确认，并保留原幂等键。禁止自动重发命令。

停止指定的一杯时，将该杯冲煮命令的 ID 作为 `ref_msg_id` 传给 `stop_brew`。用户要求定时冲煮时，说明可以定时唤醒和预热机器，然后等待用户选择。
