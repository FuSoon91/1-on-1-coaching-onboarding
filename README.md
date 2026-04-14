# 1-on-1 Coaching Onboarding Guide

This public repo helps new users get access to the private **1-on-1 Coaching** Claude plugin.

## Start here

1. Open **Claude Desktop Code**
2. Open this onboarding repo there
3. Ask Claude to guide you through setup by following the repo instructions

> [!IMPORTANT]
> Use **Claude Desktop Code** for this onboarding flow.
>
> Claude can help you check tools, verify GitHub access, and guide you step by step. You will still need to complete some manual actions yourself, especially GitHub sign-in and the final plugin installation steps in the Claude UI.

## What Claude will help you do

Claude can guide you through:
- checking whether `gh` is installed
- explaining how to install `gh` if needed
- checking whether you are authenticated with GitHub
- verifying whether you can access the private plugin repo
- telling you when to switch to manual plugin installation steps
- helping you confirm that installation succeeded

## What you still do manually

You still need to do these parts yourself:
- complete interactive GitHub sign-in / browser approval
- click through the Claude Desktop Code plugin marketplace UI
- confirm visual success states in the app

## Files in this repo

- `CLAUDE.md` — step-by-step operating instructions for Claude
- `docs/manual-plugin-install.md` — human-only plugin installation guide
- `assets/` — screenshots and image notes

## Private repo used later

The actual private plugin marketplace repo is:

- `FuSoon91/1-on-1-coaching`

Claude should help you verify access to that repo before asking you to install the plugin from it.

## Suggested first message in Claude Desktop Code

If Claude does not automatically pick up the repo guidance, tell it:

> Please read `CLAUDE.md` in this onboarding repo and guide me through the setup one step at a time.
