# live-activities-swift

A Skill for building iOS **Live Activities** in Swift with **ActivityKit** — Lock Screen UI, Dynamic Island, local and server-driven updates, interactive buttons, and multi-platform reach (Home Screen, Mac, CarPlay, Apple Watch).

This is a plain `SKILL.md` + `references/` folder, following the open **Agent Skills** standard — so it works not just in Claude, but in any AI coding agent that reads that format (Claude Code, Cursor, Codex CLI, Gemini CLI, VS Code with Copilot, and others).

## What this skill does

Once installed, it activates automatically whenever a conversation touches Live Activities — you don't need to reference it by name. Instead of the agent improvising from scratch each time, it follows a consistent, opinionated workflow:

- Enabling Live Activities in a project (Widget Extension target + Info.plist)
- Modeling `ActivityAttributes` and `ContentState` correctly (what's fixed vs. what updates)
- Building the Lock Screen card and all four Dynamic Island regions (expanded, compact leading/trailing, minimal)
- Starting, updating, and ending an activity from the app
- Push-to-start and push-to-update via APNs, including payload formats and a sample server-side sender
- Interactive buttons/toggles backed by App Intents (`LiveActivityIntent`)
- Where Live Activities show up beyond the iPhone — Home Screen, Mac menu bar, CarPlay, and the Apple Watch Smart Stack — plus Apple's Human Interface Guidelines for each
- A running list of the most common mistakes and how to diagnose them

## Why it exists

Live Activities touch several non-obvious APIs at once (ActivityKit, WidgetKit, App Intents, APNs) and have a handful of rules that are easy to get wrong — a missing Info.plist key, a `ContentState` field read from the wrong context, a payload a few bytes over the 4 KB push limit. This skill packages those details so the agent applies them consistently instead of rediscovering them (or missing them) in every conversation.

## How to install it

A skill is just a folder containing `SKILL.md` (plus, optionally, a `references/` directory like this one). Every agent below looks for that folder in its own conventional location — pick the ones you use.

### Claude.ai (web / desktop / mobile app)
1. Zip the `live-activities-swift/` folder (it needs `SKILL.md` at its root).
2. Go to your profile icon → **Settings** → **Customize** → **Skills**.
3. Click **Upload skill** and select the zip. It's private to your account, or shared org-wide if an admin provisions it (Team/Enterprise plans).

### Claude Code
- Personal, available in every project: copy the folder into `~/.claude/skills/live-activities-swift/`.
- Project-only, travels with a specific repo: copy it into `.claude/skills/live-activities-swift/` inside that repo.
- New sessions discover skills automatically; a session already running needs to be restarted to pick up changes.

### Cursor
- Project-level only (Cursor has no personal/global skills directory): copy the folder into `.cursor/skills/live-activities-swift/` at the project root. Commit that path if you want it shared with everyone who clones the repo.

### Codex CLI (OpenAI)
- Personal: `~/.codex/skills/live-activities-swift/`
- Project: `.codex/skills/live-activities-swift/`

### Gemini CLI
- Personal: `~/.gemini/skills/live-activities-swift/`
- Project: `.gemini/skills/live-activities-swift/`

### VS Code (Copilot Chat) and other editors
- Many editors also recognize the vendor-neutral `.agents/skills/live-activities-swift/` path as a fallback — useful if you want one copy shared across several tools instead of duplicating it per agent. VS Code additionally lets you add custom search paths via the `chat.agentSkillsLocations` setting if you'd rather keep it somewhere else.

### Sharing one copy across multiple agents
Since the `SKILL.md` format is identical everywhere, you don't need a separate copy per tool. Either commit the folder to `.agents/skills/` and point each agent's configuration at it, or symlink each agent's directory back to a single source of truth, e.g.:
```bash
ln -s ~/path/to/live-activities-swift ~/.claude/skills/live-activities-swift
ln -s ~/path/to/live-activities-swift ~/.gemini/skills/live-activities-swift
ln -s ~/path/to/live-activities-swift ~/.codex/skills/live-activities-swift
```

### Claude API / Claude Platform
- Upload the folder as a zip through the Skills API — see the Agent Skills documentation at `docs.claude.com` for the exact endpoint, since this can change over time.

## How to use it

You don't need to invoke it explicitly — just describe what you're building, the way you naturally would, and the agent pulls in the skill when the request matches:

- *"I want to add a Live Activity that shows delivery status on the Lock Screen and Dynamic Island."*
- *"My Live Activity isn't updating when a push comes in, the fields match but nothing changes on screen."*
- *"I need to set up the Widget Extension from scratch for a running tracker — pace, distance, elapsed time."*
- *"How do I add a cancel button to the expanded Dynamic Island?"*
- *"Does this design work correctly for the Apple Watch Smart Stack too?"*

Only the parts of the skill relevant to the request get pulled in (setup, UI, push, buttons, or Watch/multi-platform guidance) rather than the entire workflow every time. In agents that support explicit invocation (a `/skill-name` command, for instance), you can also trigger it directly if you want it to apply regardless of automatic matching — check that agent's own docs for the exact syntax, since it varies.

## What's inside

```
live-activities-swift/
├── SKILL.md                              Core workflow: setup → attributes → UI → start/update/end
├── LICENSE                               MIT
└── references/
    ├── activitykit-ui.md                 Full ActivityConfiguration template, Dynamic Island layout rules, SwiftUI Previews
    ├── push-updates.md                   Push-to-start, push-to-update, APNs payload formats, sample sender, rate limits
    ├── interactive-buttons.md            Tappable buttons/toggles via LiveActivityIntent
    ├── platform-presence-and-design.md   Home Screen/Mac/CarPlay/Watch reach, HIG design principles, AOD handling
    └── gotchas.md                        Common failure modes and how to diagnose them
```

`SKILL.md` is what's always loaded once the skill triggers; the files under `references/` are pulled in only as needed for the specific request, so a simple "build me a basic Live Activity" ask stays lean while a complex one (push, Watch, interactivity) can go as deep as it needs to.

## Updating this skill

Edit the relevant `.md` file directly and save. There's no build or packaging step — since this is just a folder, the change takes effect the next time an agent reads it (immediately for a fresh Claude.ai upload, or on the next new session for Claude Code/Cursor/Codex/Gemini CLI, since most agents cache the skill list per session).

If you're sharing this via GitHub, commit and push as normal — anyone using the shared `.agents/skills/` path or a symlink setup picks up the change automatically on their next session; anyone with a standalone copy needs to pull and re-copy it.

---
🤝 If you would like to talk with me about live activities or iOS development, connect with me on Linkedin [here](www.linkedin.com/in/vítor-bruno-243975258)
