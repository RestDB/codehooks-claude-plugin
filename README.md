# Codehooks Claude Plugin

A Claude Code plugin for building apps, APIs, automations and integrations on [Codehooks.io](https://codehooks.io).

## What it does

The plugin tells Claude Code how to work with Codehooks:

- It reads the current codehooks-js reference with `coho prompt` before writing code, so it doesn't work from memory.
- It creates projects without interactive prompts (`coho create --yes`), and inspects existing ones with `coho doctor` and `coho describe`.
- It deploys with `coho deploy` and checks the result with `coho info --examples`, `coho log` and `coho query`.
- It asks you to set secrets yourself, so the values stay out of the conversation, and to turn on passkey sign-in (the CLI can't do that yet).

The skill activates in a Codehooks project (a `config.json` with `name` and `space`, and `codehooks-js` in package.json), or when you ask to build something on Codehooks.

If you also want the agent to turn on passkey sign-in or ask you for secrets through a link, add the [Codehooks remote MCP](https://codehooks.io/docs/remote-mcp) next to the plugin.

## Prerequisites

```bash
npm install -g codehooks
coho login
```

## Installation

Add the marketplace and install the plugin:

```
/plugin marketplace add RestDB/codehooks-claude-plugin
/plugin install codehooks@codehooks
```

Or for local development/testing:

```bash
claude --plugin-dir ./codehooks-claude-plugin/plugin
```

## Usage

### Automatic (existing project)

Open a Codehooks project directory — Claude activates the skill when you ask it to build or change something.

### Explicit

Run `/codehooks:backend` to start a new project, or when the skill hasn't activated on its own.

## Plugin Structure

```
plugin/.claude-plugin/plugin.json          Plugin manifest
plugin/commands/backend.md                 /codehooks:backend command
plugin/skills/codehooks-backend/SKILL.md   The skill
```

The code examples live in the reference that `coho prompt` prints, so there is one maintained copy.

## License

MIT
