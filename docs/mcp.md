# CoffeeBuddy MCP setup guide

**English** · [简体中文](mcp.zh-CN.md)

The CoffeeBuddy Model Context Protocol (MCP) server gives an app access to the coffee machines linked to a user’s account. Start by reading a machine’s menu in an AI client, then call the same tools from your own app.

## Connect an AI client

Add a remote server in your client’s MCP settings.

| Setting | Value |
| --- | --- |
| Server name | `coffeebuddy` (choose any local name) |
| URL | `https://cmap.citaly.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth with the user’s CoffeeBuddy account |

For example, in the Codex CLI, run:

```sh
codex mcp add coffeebuddy --url https://cmap.citaly.com/mcp
```

Follow the browser prompts to sign in and grant access. If you’ve already added the server and need to sign in, run `codex mcp login coffeebuddy`. If your client supports agent skills, follow its instructions to install the [CoffeeBuddy Skill](../skills/coffeebuddy/SKILL.md).

## Verify your first call

1. Ask the assistant, “Which coffee machines are linked to my account?” The tool is `list_devices` and its arguments are `{}`. A successful response contains `data.devices`. An empty array means the connection works and the account has no linked machines.
2. If the account has multiple machines, ask the user to choose one. Pass its `device_id` to `get_device_context` to read the machine’s state, current beans, and menu. Drinks the machine can make have `availability` set to `available` in `data.current_bean.recipes`. If no beans have been set, `current_bean` is `null`.
3. If the list is empty and the user wants to pair a machine, ask them to open the account pairing screen on the machine. Call `bind_device` with the six-digit `pair_code` as a string and a new UUID as the `idempotency_key`. Use the returned `device_id` to read the menu.

## Connect your own app

Use an MCP client SDK that supports Streamable HTTP and OAuth. Set the server URL as the OAuth `resource`. Discover the authorization endpoint, then sign each user in through their browser using the authorization code flow with PKCE S256. Clients that use dynamic registration can find the `registration_endpoint` in the authorization server metadata. [Protected resource metadata](https://cmap.citaly.com/.well-known/oauth-protected-resource/mcp) · [Authorization server metadata](https://cmap.citaly.com/.well-known/oauth-authorization-server)

After MCP initialization, call `tools/list` for the tool names and input schemas. For a first read-only request, pass these parameters to `tools/call`:

```json
{
  "name": "list_devices",
  "arguments": {}
}
```

Read the response from the tool result’s `structuredContent`. Success returns `ok: true` and `data`. A tool-level error returns `ok: false`, `error`, and `message`.

### Tools and permissions

| Required OAuth scopes | Tools | What they do |
| --- | --- | --- |
| `devices:read` | `list_devices`, `get_device_context` | List machines and read their state, capabilities, beans, and menus |
| `devices:read` | `get_command_result`, `get_after_sales` | Check a command submitted through this client or find the brand’s support contacts |
| `devices:read` + `devices:bind` | `bind_device` | Pair a machine using its six-digit code |
| `devices:read` + `devices:control` | `prepare_brew`, `start_brew`, `stop_brew` | Prepare a recipe for review, start a brew, or request a stop |
| `devices:read` + `devices:control` | `set_power`, `manage_wakeup_schedule`, `rename_device` | Put a machine in standby or wake it, manage scheduled wake-ups, or change its nickname for this account |

A menu viewer only needs `devices:read`. If a user later wants to pair or control a machine, start a new OAuth authorization flow and request the additional scope.

### Brew a drink from the menu

1. Choose an available `recipe_key` from the target machine’s menu. Call `prepare_brew` with the `device_id`, the `recipe_key`, and a new UUID as the `idempotency_key`. The result is a fixed recipe proposal for the user to review. Preparing the proposal does not start the machine.
2. Show the machine name and the returned recipe summary. When the user confirms a cup is in place **and asks to start**, call `start_brew` with the `proposal_id` and a fresh `idempotency_key`.
3. When the service returns a submission receipt, show “Submitted.” Call `get_command_result` with the `device_id` and the receipt’s `msg_id`. Show “Brew complete” once the machine acknowledges completion for that brew (`device_ack_status=completed`).

Before sending a start, stop, or power command, save the target `device_id` and the command’s `idempotency_key`. If the connection drops during submission, use those original values to call `get_command_result` up to three times. If the result is still unknown, keep the key and tell the user the submission is unconfirmed. Never automatically resubmit it.

To stop a specific cup, pass the original brew command’s `msg_id` as the `ref_msg_id` to `stop_brew`. Schedules support waking and preheating the machine. Brewing requires the user’s confirmation for that cup.
