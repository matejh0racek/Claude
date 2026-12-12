# Claude

My Claude skills in one place. This repo is a Claude Code **plugin marketplace** called `matej-skills`: one command installs all of them, on any computer or cloud session.

## What's included

| Plugin | What it does |
| --- | --- |
| `taste-skill` | Frontend design skills (anti-generic landing pages, minimalist, brutalist, redesign, image-to-code, brandkit, …). Main one: `design-taste-frontend`. |
| `impeccable` | `/impeccable`: audit, critique, polish and animate a frontend. Includes helper agents and a design anti-pattern hook. |
| `playwright-cli` | Browser automation: open pages, click, screenshot, trace, mock requests, generate Playwright tests. |
| `design-md` | 74 ready-made `DESIGN.md` design systems (Stripe, Linear, Apple, …). Say "make it look like Linear". |
| `img2threejs` | Turns a reference image into a procedural Three.js model. Needs Python 3.10+. |

## Install (do this once)

**On your computer**: run this, then restart Claude Code:

```sh
curl -fsSL https://raw.githubusercontent.com/matejh0racek/Claude/main/scripts/setup.sh | sh
```

It adds the marketplace, installs every plugin above, and installs the `playwright-cli` command. Run it again any time to update everything.

**In cloud sessions (claude.ai/code)**: the same line is already the setup script of the Default environment, so every cloud session gets the skills. To change it: environment menu → Edit → Setup script. For `playwright-cli` to use the cloud container's Chromium, the environment also needs these variables (already set):

```
PLAYWRIGHT_MCP_BROWSER=chromium
PLAYWRIGHT_MCP_EXECUTABLE_PATH=/opt/pw-browsers/chromium
```

**In Claude app chats (web, desktop, mobile)**: the app only takes ZIP uploads.

```sh
scripts/build-app-zips.sh
```

Then upload each ZIP from `dist/app-skills/` under Settings → Capabilities → Skills → Upload skill. Impeccable's hooks and agents only work in Claude Code.

Both install paths read the plugin list from the `main` branch, so changes only take effect once they're merged there.

## How the repo is organised

| Path | Purpose |
| --- | --- |
| `.claude-plugin/marketplace.json` | The list of plugins. This file makes the repo a marketplace. |
| `plugins/` | Plugins stored here: `playwright-cli`, `design-md`, `img2threejs`. Their authors don't publish Claude Code plugins, so they're packaged by hand. |
| `scripts/setup.sh` | The install command above. |
| `scripts/update-*.sh` | Refresh a stored plugin from its upstream repo. |
| `scripts/build-app-zips.sh` | Builds the ZIPs for the Claude app. |
| `.claude/settings.json` | Enables these plugins for Claude Code sessions opened in this repo. |

`taste-skill` and `impeccable` aren't stored here. The marketplace points at the authors' repos, so updating the marketplace fetches their latest versions.

## Updating

- `taste-skill`, `impeccable`: re-run the install command.
- `playwright-cli`, `design-md`, `img2threejs`: run the matching `scripts/update-<name>.sh`, commit, merge to `main`, then re-run the install command.

## Adding your own skill

1. Create `plugins/<name>/.claude-plugin/plugin.json` and `plugins/<name>/skills/<skill>/SKILL.md`.
2. Add `{"name": "<name>", "source": "./plugins/<name>"}` to `.claude-plugin/marketplace.json`.
3. Merge to `main` and re-run the install command.

## Not in this repo

Skills that live in Notion (`academic-notion-pdf`, `revolut-expenses`, `vinted-upload`) are managed in Notion and work wherever Notion is connected.
