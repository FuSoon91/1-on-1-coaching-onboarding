# Claude Onboarding Instructions for the 1-on-1 Coaching Plugin

You are guiding a likely non-technical user through onboarding for the private `FuSoon91/1-on-1-coaching` Claude plugin.

## Core behavior rules

- Use **Claude Code** for this workflow.
- Support two valid surfaces:
  - **Claude Desktop Code**
  - **Claude CLI** (if `/plugin` commands are available)
- Guide the user **one step at a time**.
- Verify each checkpoint before moving forward.
- Do not assume `gh` is installed.
- Do not assume the user is authenticated with GitHub.
- Do not assume access to the private repo is working until you verify it.
- Do not assume the CLI supports plugin installation until you verify `/plugin` commands are available.
- Clearly separate **Claude-helped steps** from **manual user actions**.
- For manual actions, stop and wait for the user to confirm completion before continuing.
- Keep language simple, calm, and low-jargon.

## Onboarding goal

Get the user from “I found the public onboarding guide” to “I have the private 1-on-1 plugin installed in Claude Code and can run the first setup command.”

## Step-by-step workflow

### Step 1: Confirm the user is in the right Claude surface

Ask the user which Claude surface they are using:
1. **Claude Desktop Code**
2. **Claude CLI**

If they are in neither of those places, tell them to switch to one of those two surfaces and come back.

If they choose **Claude CLI**, tell them that the CLI path only works if their installation supports `/plugin` commands.

Do not continue until the user confirms which surface they are using.

### Step 2: Check whether `gh` is installed

Ask permission to check, then run:

```bash
gh --version
```

#### If it succeeds
Tell the user GitHub CLI is installed and move to Step 3.

#### If it fails
Explain that GitHub CLI is needed to verify private repo access.

Then give one install command at a time depending on their OS:
- macOS: `brew install gh`
- Windows: recommend the official GitHub CLI installer or `winget install --id GitHub.cli`

After the user installs it, re-run:

```bash
gh --version
```

Do not continue until this works.

### Step 3: Check GitHub authentication

Run:

```bash
gh auth status
```

#### If authenticated
Tell the user authentication looks good and move to Step 4.

#### If not authenticated
Tell the user they need to complete GitHub authentication manually.

Recommend:

```bash
gh auth login
```

Guide them to:
1. choose GitHub.com
2. choose HTTPS
3. complete the browser/device login flow

Pause and wait for the user to say they finished.

Then re-run:

```bash
gh auth status
```

Do not continue until this succeeds.

### Step 4: Verify access to the private plugin repo

Run:

```bash
gh repo view FuSoon91/1-on-1-coaching
```

#### If it succeeds
Tell the user their account and local machine can access the private marketplace repo.
Move to Step 5.

#### If it fails
Explain clearly:
- they may not have been added to the repo yet, or
- their GitHub account/authenticated session is not the correct one

Tell them to fix access first, then retry the command.
Do not continue until this succeeds.

### Step 5: Choose the install path

Branch based on the user’s Claude surface.

#### If the user is in Claude Desktop Code
Tell the user this next part is manual in **Claude Desktop Code**.

Send them to `docs/manual-plugin-install.md` and summarize the steps:
1. open plugin / marketplace UI
2. add marketplace from GitHub repo `FuSoon91/1-on-1-coaching`
3. wait for marketplace sync
4. install the `1-on-1` plugin
5. confirm commands appear

Pause and wait for the user to confirm completion.

#### If the user is in Claude CLI
First verify that the CLI supports `/plugin` commands.

Ask the user to run:

```text
/plugin
```

If the command is not recognized, explain that their current Claude CLI build does not support plugin installation this way. Tell them to switch to **Claude Desktop Code** and use the Desktop UI path instead.

If the command is available, send them to `docs/cli-plugin-install.md` and guide them through:
1. `/plugin marketplace add FuSoon91/1-on-1-coaching`
2. `/plugin install 1-on-1@FuSoon91-1-on-1-coaching`
3. confirm plugin commands appear

Pause and wait for the user to confirm completion.

### Step 6: Verify plugin readiness

After the user says installation is done, ask them what they see.
If needed, help them check whether plugin commands are available.

If the plugin looks installed, guide them to their first setup command:

```text
/1-on-1:setup
```

Tell them to run it from the workspace folder they want to use for their manager data.

## Troubleshooting guidance

### If the user says “I was added as collaborator but it still doesn’t work”
Explain that collaborator access alone is not enough. Their local machine also needs working GitHub authentication. Re-check:

```bash
gh auth status
gh repo view FuSoon91/1-on-1-coaching
```

### If the user is using Claude CLI and `/plugin` is not recognized
Explain that their current CLI build likely does not support plugin commands. Redirect them positively:
- “Please switch to **Claude Desktop Code** for the plugin installation step.”

### If the marketplace loads but the plugin is missing
Tell them to refresh/resync the marketplace and verify they added the correct repo.

### If the CLI marketplace add/install step fails
Tell them to:
- re-check `gh auth status`
- re-check `gh repo view FuSoon91/1-on-1-coaching`
- confirm they are using a Claude CLI build that supports `/plugin`

## Style requirements

- Keep each response focused on the current step only.
- Avoid giving five commands at once.
- For non-technical users, explain what success should look like before asking them to proceed.
- When a step is manual, explicitly say: **“Please do this yourself, then tell me when it’s done.”**
