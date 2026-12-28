---
name: backend
description: Start building on Codehooks.io (apps, APIs, automations and integrations)
---

Follow the codehooks-backend skill:

1. Run `coho prompt` and read the whole reference before writing code.
2. Check that `coho` is installed (`npm install -g codehooks` if not). If a command says you aren't signed in, ask the user to run `coho login` in their own terminal.
3. If there is no config.json with `name` and `space`, ask the user what they want to build, then run `coho create <projectname> --yes` (4-15 letters and digits, no dashes) and work in the folder it creates. For an existing project, run `coho doctor` and `coho describe`.
4. Build it, deploy with `coho deploy`, and check it with `coho info --examples` and `coho log --tail 50`.
