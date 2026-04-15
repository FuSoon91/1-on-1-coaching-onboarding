# Manual Plugin Installation in Claude Desktop Code

Use this guide after Claude has already helped you verify:

- GitHub CLI (`gh`) is installed
- GitHub authentication is working
- you can access the private repo `FuSoon91/1-on-1-coaching`

## Use Claude Desktop Code

This guide is for the **Desktop UI path** in **Claude Desktop Code**.

If you want the command-based path instead, use `docs/cli-plugin-install.md`.

## Manual steps

1. Open **Claude Desktop Code**
2. Open the **Plugin** / marketplace area
3. Choose the option to add a marketplace from GitHub
4. Enter this repo:

```text
FuSoon91/1-on-1-coaching
```

5. Wait for the marketplace to sync
6. Find the plugin named:

```text
1-on-1
```

7. Install it
8. Confirm the plugin is enabled and its commands appear

## What success looks like

You should now be able to use plugin commands such as:

```text
/1-on-1:setup
/1-on-1:prep
/1-on-1:debrief
```

## If something goes wrong

### Marketplace will not load
Go back and verify in Claude-guided setup that this command works:

```bash
gh repo view FuSoon91/1-on-1-coaching
```

### Plugin is not visible after adding the marketplace
Try refreshing the marketplace and make sure the repo name was entered exactly.

### Commands still do not appear
Try refreshing Claude Desktop Code and confirm the plugin actually installed, not just the marketplace.

## Screenshot placeholders

Add screenshots here later for:
- Claude Desktop Code entry point
- Add marketplace screen
- Marketplace synced state
- Install plugin screen
- Installed success state
