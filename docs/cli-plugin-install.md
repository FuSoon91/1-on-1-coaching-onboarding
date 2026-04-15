# Plugin Installation in Claude CLI

Use this guide after Claude has already helped you verify:

- GitHub CLI (`gh`) is installed
- GitHub authentication is working
- you can access the private repo `FuSoon91/1-on-1-coaching`
- your Claude CLI build supports `/plugin` commands

## Use the CLI path only when `/plugin` is available

Before using this guide, confirm your Claude CLI recognizes `/plugin` commands.

If `/plugin` is not recognized, switch to the Desktop UI path in `docs/manual-plugin-install.md`.

## Install commands

Run these commands in Claude CLI:

```text
/plugin marketplace add FuSoon91/1-on-1-coaching
/plugin install 1-on-1@FuSoon91-1-on-1-coaching
```

## What success looks like

After installation, plugin commands such as these should be available:

```text
/1-on-1:setup
/1-on-1:prep
/1-on-1:debrief
```

## If something goes wrong

### `/plugin` is not recognized
Your current Claude CLI build likely does not support plugin installation commands.
Use **Claude Desktop Code** and follow `docs/manual-plugin-install.md` instead.

### Marketplace add or install fails
Re-check:

```bash
gh auth status
gh repo view FuSoon91/1-on-1-coaching
```

Then confirm you are using a Claude CLI build that supports `/plugin`.

### Commands still do not appear
Try re-running the install step and confirm the install succeeded, not just the marketplace add step.
