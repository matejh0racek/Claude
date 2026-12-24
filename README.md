# Claude

My Claude skills, installed with one command.

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/matejh0racek/Claude/main/scripts/setup.sh | sh
```

Restart Claude Code afterwards. Run it again any time to update.

- **Cloud sessions:** already done (it's the Default environment's setup script).
- **Claude app chats:** run `scripts/build-app-zips.sh`, then upload the ZIPs in Settings → Capabilities → Skills.

## What you get

- `taste-skill`: frontend design skills
- `impeccable`: `/impeccable` to audit and polish a frontend
- `playwright-cli`: browser automation
- `design-md`: "make it look like Linear"
- `img2threejs`: reference image to Three.js model

## Adding a skill

Put it in `plugins/<name>/skills/<skill>/SKILL.md`, add `plugin.json`, and list it in `.claude-plugin/marketplace.json`. Merge to `main`.

## GTI Nav

A turn-by-turn navigation app with a VW Polo GTI look.

- `gti-nav/`: iPhone + CarPlay (see its README; the reasons behind the design are in `gti-nav/DECISIONS.md`)
- `gti-nav-android/`: Android + Android Auto (see its README)
