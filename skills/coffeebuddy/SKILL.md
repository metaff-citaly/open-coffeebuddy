---
name: coffeebuddy
description: Use CoffeeBuddy to pair a machine, check its beans or menu, brew or stop a drink, manage power or wake-up schedules, or find device support. Answer general coffee questions directly.
---

# CoffeeBuddy

## Connect

Find CoffeeBuddy in the client's tool catalog. If unconfigured, add `https://cmap.citaly.com/mcp` as a Streamable HTTP server with OAuth when authorized, or guide the user through setup. For an existing connection, open its OAuth flow if sign-in or additional consent is needed.

## Select or pair a machine

Call `list_devices`. Match the requested machine by name. If none was specified, use the only machine or ask which one. Report a listed machine's offline status.

If the list is empty, offer to pair. Ask for the six-digit code on the machine's account pairing screen. Call `bind_device`, then resume the original request with the returned `device_id`. If binding is unconfirmed, use the original code and key with `lookup_only=true`.

## Brew and report

1. Use `get_device_context` for the current menu and capabilities. For a menu question, show the available drinks. For an order, call `prepare_brew` with an available `recipe_key` or a supported custom `recipe`.
2. Show the machine name (or ID) and the returned recipe summary. After the user confirms cup placement and asks to start, call `start_brew` with the `proposal_id` and a fresh `idempotency_key`.
3. Report the initial receipt as submitted. Use `get_command_result` for progress. Report completion only after the machine confirms that brew completed.

Before a start, stop, or power command, save the device ID and request key. If submission is uncertain, query `get_command_result` with both up to three times. If unresolved, report uncertainty and retain the key. Never automatically resubmit.

To stop a specific cup, pass its brew command ID to `stop_brew` as `ref_msg_id`. For timed brewing requests, offer scheduled wake-up and preheating only, then wait for the user's choice.
