# live-activities-swift-skill

A Claude skill for building iOS **Live Activities** in Swift with **ActivityKit** — Lock Screen UI, Dynamic Island, local and server-driven updates, interactive buttons, and multi-platform reach (Home Screen, Mac, CarPlay, Apple Watch).

## What this skill does

When installed, this skill automatically activates whenever a conversation touches Live Activities — Claude doesn't need to be told to use it, it triggers on its own based on the topic. Once active, it guides Claude through a consistent, opinionated workflow instead of improvising from scratch each time:

- Enabling Live Activities in a project (Widget Extension target + Info.plist)
- Modeling `ActivityAttributes` and `ContentState` correctly (what's fixed vs. what updates)
- Building the Lock Screen card and all four Dynamic Island regions (expanded, compact leading/trailing, minimal)
- Starting, updating, and ending an activity from the app
- Push-to-start and push-to-update via APNs, including payload formats and a sample server-side sender
- Interactive buttons/toggles backed by App Intents (`LiveActivityIntent`)
- Where Live Activities show up beyond the iPhone — Home Screen, Mac menu bar, CarPlay, and the Apple Watch Smart Stack — plus Apple's Human Interface Guidelines for each
- A running list of the most common mistakes and how to diagnose them

## Why it exists

Live Activities touch several non-obvious APIs at once (ActivityKit, WidgetKit, App Intents, APNs) and have a handful of rules that are easy to get wrong — a missing Info.plist key, a `ContentState` field read from the wrong context, a payload a few bytes over the 4 KB push limit. This skill packages those details so Claude applies them consistently instead of rediscovering them (or missing them) in every conversation.

## How to install it

1. Open the `.skill` file Claude shared (`live-activities-swift.skill`) or its `SKILL.md`.
2. Click **Save skill**. This installs it into your profile — from then on it's available in every conversation, not just this one.

If your organization doesn't allow skill creation, the **Save skill** button won't appear; in that case you can still paste the `SKILL.md` contents into a conversation directly when you want the guidance.

## How to use it

You don't need to reference the skill by name — just describe what you're building, the way you naturally would:

- *"I want to add a Live Activity that shows delivery status on the Lock Screen and Dynamic Island."*
- *"My Live Activity isn't updating when a push comes in, the fields match but nothing changes on screen."*
- *"I need to set up the Widget Extension from scratch for a running tracker — pace, distance, elapsed time."*
- *"How do I add a cancel button to the expanded Dynamic Island?"*
- *"Does this design work correctly for the Apple Watch Smart Stack too?"*

Claude will pick up the relevant parts of the skill (setup, UI, push, buttons, or Watch/multi-platform guidance) based on what the request actually needs, rather than dumping the entire workflow every time.

## What's inside

```
live-activities-swift/
├── SKILL.md                              Core workflow: setup → attributes → UI → start/update/end
└── references/
    ├── activitykit-ui.md                 Full ActivityConfiguration template, Dynamic Island layout rules, SwiftUI Previews
    ├── push-updates.md                   Push-to-start, push-to-update, APNs payload formats, sample sender, rate limits
    ├── interactive-buttons.md            Tappable buttons/toggles via LiveActivityIntent
    ├── platform-presence-and-design.md   Home Screen/Mac/CarPlay/Watch reach, HIG design principles, AOD handling
    └── gotchas.md                        Common failure modes and how to diagnose them
```

`SKILL.md` is what's always loaded once the skill triggers; the files under `references/` are pulled in only as needed for the specific request, so a simple "build me a basic Live Activity" ask stays lean while a complex one (push, Watch, interactivity) can go as deep as it needs to.

## Updating this skill

If something about ActivityKit changes (a new iOS release, a corrected detail, a pattern you'd rather Claude use), just ask Claude to update the skill — point out what should change, and it can edit the relevant file and repackage it, preserving the same name so it replaces the installed version rather than creating a duplicate.
