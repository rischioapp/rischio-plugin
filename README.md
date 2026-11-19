# Rischio plugin

[Rischio](https://rischio.io) is geotechnical and hydraulic design software: retaining walls, footings, piles and open channels. This plugin connects your agent to Rischio's MCP server, so it works on your Rischio models with the same engine as the editor.

Everything the agent does lands in your studio, at [studio.rischio.io](https://studio.rischio.io), where you review it, keep editing it and hand in its calculation report. Every number comes from Rischio's engine.

## What it adds

One MCP server, `https://studio.rischio.io/mcp`, with eight tools:

| Tool | What it does |
| --- | --- |
| `list_tools` | Lists Rischio's tools and their templates |
| `get_tool_schema` | Gets a tool's parameters |
| `list_models` | Lists your models |
| `get_model` | Gets a model and its results: each check with its value, its trace and its limit |
| `create_model` | Creates a model from a template or from parameters the engine checks |
| `update_model` | Changes a model's parameters |
| `calculate_model` | Calculates a model |
| `suggest_fixes` | Where a check fails, asks Rischio how to fix it |

It can't delete a model, and it doesn't see your account, your plan or your billing.

## Before you start

You need a Rischio account whose plan includes agents: Professional, its 14-day trial, or the Education plan.

## Install

**Cursor.** Install the plugin from Cursor's Customize page. Or add the server yourself, in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "rischio": {
      "url": "https://studio.rischio.io/mcp"
    }
  }
}
```

**Other agents** (Claude, Claude Code, ChatGPT, VS Code): [Connect your agent](https://rischio.io/docs/ai/mcp/).

The first time, your agent sends you to Rischio to sign in and allow it. Rischio asks what the agent will be able to do before you say yes. There is no key to copy and nothing to configure.

## Try it

- "Which of my Rischio models fail? Fix the one closest to passing the way Rischio suggests, and calculate it again."
- "Open Rischio's template for an earth irrigation canal in US units and run it at 60 ft³/s."
- "In Rischio, check a 1.5 m square footing under 900 kN dead and 500 kN live load on medium dense sand."

## Good to know

- **One agent at a time.** Your account works with one agent at a time, as it does with one browser. Connecting a new one disconnects the one before. To disconnect an agent, open **Settings › Agents** in the studio.
- **Limits.** An agent's calculations count with yours: 30 a minute and 500 a day.
- **What your agent sees.** What it reads of your models goes to its provider, under your terms with that provider.

## Links

- [Docs: connect your agent](https://rischio.io/docs/ai/mcp/) and [the tools, one by one](https://rischio.io/docs/ai/mcp-tools/)
- [Support](https://rischio.io/contact/)
- [Privacy policy](https://rischio.io/privacy-policy/) and [Terms](https://rischio.io/terms-and-conditions/)

## License

The files in this repository are under the [MIT License](LICENSE). Rischio's name and logo are Rischio S.A.S.'s and aren't covered by it. Rischio itself is a hosted service, used under its [Terms](https://rischio.io/terms-and-conditions/).
