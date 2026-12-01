# Open CoffeeBuddy

**English** · [简体中文](README.zh-CN.md)

Build AI apps for your coffee machine. Through the CoffeeBuddy Model Context Protocol (MCP) server, an app can see which beans are in the machine, read its menu, and prepare a recipe. Once the user confirms a cup is in place and asks to start, the app can brew it.

A good first step for a browser extension or a desktop barista is to read the menu on your own machine.

## Get started

| What would you like to do? | Where to start |
| --- | --- |
| Connect an AI client or call CoffeeBuddy tools from your app | [MCP setup guide](docs/mcp.md) |
| Teach an AI assistant to select a machine, prepare a recipe, and track a brew | [CoffeeBuddy Skill](skills/coffeebuddy/SKILL.md) |
| Find inspiration for your next app | [Eight CoffeeBuddy app ideas](docs/app-ideas.md#english) |
| Browse apps built with CoffeeBuddy MCP | [App directory](apps/) |
| Submit your own app | [Contribution guide](CONTRIBUTING.md) |

## Try it

In a client that supports remote MCP servers and OAuth, add `https://cmap.citaly.com/mcp` as a Streamable HTTP server and sign in with your CoffeeBuddy account. Then ask your assistant:

> Which coffee machines are linked to my account? What can I make with one of them today?

An empty device list still confirms the connection works. You can then pair a machine using the six-digit code on its screen. [Connection and pairing instructions](docs/mcp.md)

## License

The documentation, Skill, and app code in this repository are available under the [MIT License](LICENSE). Citaly hosts the MCP service. Each user connects through their own CoffeeBuddy account.
