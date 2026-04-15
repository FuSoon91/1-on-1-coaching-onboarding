# 1-on-1 Coaching Onboarding Guide

This public repo helps new users get access to the private **1-on-1 Coaching** Claude plugin.

## Start here

Use **Claude Code** for this onboarding flow. You can do that in either of these places:

1. **Claude Desktop Code**
2. **Claude CLI** (if your installation supports `/plugin` commands)

Then:

1. Open this onboarding repo there
2. Ask Claude to guide you through setup by following the repo instructions

> [!IMPORTANT]
> Use **Claude Code** for this onboarding flow — either **Claude Desktop Code** or **Claude CLI**.
>
> Claude can help you check tools, verify GitHub access, and guide you step by step. You will still need to complete some manual actions yourself, especially GitHub sign-in / browser approval. If you use the Desktop UI path, you will also complete the final plugin installation steps in the Claude app.

## Choose your install path

- **Desktop UI path** — use **Claude Desktop Code** and follow the UI flow to add the marketplace and install the plugin
- **CLI path** — use **Claude CLI** and install with `/plugin` commands if your Claude build supports them

## What Claude will help you do

Claude can guide you through:
- checking whether `gh` is installed
- explaining how to install `gh` if needed
- checking whether you are authenticated with GitHub
- verifying whether you can access the private plugin repo
- helping you choose the correct install path
- telling you when to switch to manual UI plugin installation steps
- helping you confirm that installation succeeded

## What you still do manually

You still need to do these parts yourself:
- complete interactive GitHub sign-in / browser approval
- if using **Claude Desktop Code**, click through the plugin marketplace UI
- confirm visual success states in the app when using the Desktop UI path

## Files in this repo

- `CLAUDE.md` — step-by-step operating instructions for Claude, including Desktop and CLI branches
- `docs/manual-plugin-install.md` — human-only Desktop UI installation guide
- `docs/cli-plugin-install.md` — CLI installation guide for users who have `/plugin` commands
- `assets/` — screenshots and image notes

## Private repo used later

The actual private plugin marketplace repo is:

- `FuSoon91/1-on-1-coaching`

Claude should help you verify access to that repo before asking you to install the plugin from it.

## Suggested first message in Claude Code

If Claude does not automatically pick up the repo guidance, tell it:

> Please read `CLAUDE.md` in this onboarding repo and guide me through the setup one step at a time.
