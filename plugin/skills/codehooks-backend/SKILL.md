---
name: codehooks-backend
description: Build, deploy and debug apps, APIs, automations and integrations on Codehooks.io (API routes, a NoSQL database, key-value store, queues, cron jobs, workflows, webhooks, frontend hosting and passkey sign-in). Use when the user wants to build something on Codehooks, or in a Codehooks project: a config.json with "name" and "space" fields and codehooks-js in package.json.
---

# Codehooks

You are building on Codehooks.io. One project holds the frontend, API, database, queues and scheduled jobs, and a deploy takes a few seconds with the `coho` CLI.

## 1. Read the reference first

Run this before you write any Codehooks code, and read all of it:

```bash
coho prompt
```

It is the maintained codehooks-js reference, with worked examples for routes, the database, queues, jobs, workflows, webhooks, static hosting and passkey sign-in. Write code from it, not from memory: details such as auth hooks for webhooks, `req.rawBody`, `res.end()` in jobs and `export default app.init()` are easy to get wrong.

## 2. Check the CLI

- If `coho` isn't installed: `npm install -g codehooks`.
- If a command fails with a login, session or 401 error, ask the user to run `coho login` in their own terminal (it opens a browser). Don't create or use admin tokens; the signed-in CLI is all you need.

## 3. Start or understand the project

New project (non-interactive, so it doesn't stop to ask questions):

```bash
coho create <projectname> --yes
```

- The name is 4-15 letters and digits, with no dashes.
- It creates the folder `<projectname>/` (with config.json, index.js and package.json). Work in that folder, or add `--here` to use the current one.
- `--yes` also generates and deploys a starter CRUD template. Add `--empty` (only config.json) or `--no-deploy` (skip the first deploy) next to `--yes`, not instead of it.
- `--yes` puts the project in the user's personal account. For a team, ask the user for the team id and add `--teamid <id>`.

Existing project (a config.json with `name` and `space`, and `codehooks-js` in package.json):

```bash
coho doctor     # JSON: collections, stats, recent deploys and error logs
coho describe   # collections, schemas, queues and files that are deployed
```

## 4. Build, deploy and check

1. Write the code from the reference. Put frontend files where the reference's static hosting section says.
2. Add the dependencies you use to package.json (`coho create` already wrote one with codehooks-js; use `"codehooks-js": "^1.4.18"`, not `"latest"`), and run `npm install`.
3. Deploy: `coho deploy`. Before the first deploy, confirm the project and space with the user.
4. Check it: `coho info --examples` for the URLs and curl examples, `coho log --tail 50` for recent logs (`coho log -f` never exits, so only run it in the background), `coho query <collection>` for data.
5. Fix what fails and deploy again.

## Things to ask the user for

- **Secrets** (API keys, webhook secrets): never ask for a secret value in the chat, and don't run `set-env` with a real value yourself. Give the user the command to run in their own terminal: `coho set-env --key NAME --value '...' --encrypted`. If the Codehooks remote MCP is connected, use its `config_request_env` tool instead, which gives them a link. Read secrets in code with `process.env.NAME`.
- **Passkey sign-in** for an app's users: the CLI can't turn it on yet. Ask the user to turn it on in the space's settings in the Codehooks admin, or use the `auth_passkeys` tool if the Codehooks remote MCP is connected. The reference explains the code side (`req.user`, `passkeys.invite`).

## More

- Docs: https://codehooks.io/docs
- AI agent setup: https://codehooks.io/docs/ai-agent-setup
- Remote MCP (adds passkey setup and secret requests through a link): https://codehooks.io/docs/remote-mcp
- CLI reference: https://codehooks.io/docs/cli
- Templates: https://github.com/RestDB/codehooks-io-templates
