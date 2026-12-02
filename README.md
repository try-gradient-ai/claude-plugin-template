# Example Brand plugin for Claude

> **Template:** Start with [TEMPLATE.md](TEMPLATE.md). It has the prompt that turns this repository into your own plugin. The prompt deletes this line and TEMPLATE.md when it is done.

This repository holds the Example Brand plugin for Claude. The plugin connects Claude to Example Brand's hosted MCP server and adds a skill that tells Claude how to use it. See [plugins/example-brand/README.md](plugins/example-brand/README.md) for what the plugin does and what data it sends.

## Install

In Claude, find **Example Brand** in the plugin directory and select **Install**.

In Claude Code:

```
/plugin marketplace add example-org/example-brand-claude-plugin
/plugin install example-brand@example-brand
```

To add only the MCP server:

```
claude mcp add --transport http example-brand https://mcp.example.com/mcp
```

## Layout

| Path | Contents |
| - | - |
| `.claude-plugin/marketplace.json` | Marketplace that lists the plugin, with its category and search tags |
| `plugins/example-brand/.claude-plugin/plugin.json` | Plugin manifest: name, description, keywords and listing links |
| `plugins/example-brand/.claude-plugin/icon.png` | Listing icon |
| `plugins/example-brand/.mcp.json` | The remote MCP server |
| `plugins/example-brand/skills/` | The skill that tells Claude how to use the tools |
| `plugins/example-brand/README.md` | What users read: what it does, its data, example prompts |
| `SUBMITTING.md` | How to submit to the Claude plugin directory, and the pre-submission checklist |

## Release a new version

1. Raise `version` in `plugins/example-brand/.claude-plugin/plugin.json`.
2. Run `claude plugin validate --profile directory --strict plugins/example-brand`.
3. Merge to `main`. The directory finds the new commit and checks it.

## License

MIT (set in `plugins/example-brand/.claude-plugin/plugin.json`)
