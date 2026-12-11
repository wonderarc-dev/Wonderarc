# Wonderarc

**Claude Code, Codex and your own agents in one Mac app, with one shared Brain.**

When Claude Code hits its limit, open Codex in the same repo. It already knows what you decided.

Runs on your Mac, with your own Claude and Codex subscriptions.

[Website](https://wonderarc.dev) · [Download](https://github.com/wonderarc-dev/Wonderarc/releases/latest) · [Release notes](CHANGELOG.md) · [Report a bug](https://github.com/wonderarc-dev/Wonderarc/issues/new/choose)

![Wonderarc: all Claude Code, Codex and Wonderarc sessions in one list, grouped by "needs you", "running" and "new"](docs/images/sessions.webp)

## What it does

- **All your sessions in one place.** Claude Code and Codex sessions from the terminal, VS Code or the desktop apps show up in one list, grouped by project, with their branch. Wonderarc pings you when a session needs you: an approval, a question, an error or a hit limit.
- **One shared Brain.** Decisions, notes and files go into one Brain that belongs to your account. Claude Code and Codex read and write it through the Wonderarc connector (MCP), so the next agent starts with what the last one learned.
- **Wonder Talk.** Talk to your agents instead of typing, and bring other agents into the same call.
- **Agents that keep working.** Your own Wonderarc agents run in the background, also while the window is closed. Watchers and schedules (morning briefing, daily wrap-up, mail and calendar triggers) report back when something is done or needs a decision.
- **Your Mac, your subscriptions.** Wonderarc uses the Claude and Codex subscriptions you already have on your Mac.

## Screenshots

Screenshots use demo data and show the English interface.

| | |
|---|---|
| ![Chat with Codex that picks up a task from Claude Code, lists the decisions it found in the Brain, with Sources and Team widgets next to the chat](docs/images/chat.webp) | ![The Brain with its file tree next to the network of notes, decisions and projects](docs/images/brain.webp) |
| **Chat.** Codex picks up where Claude Code stopped and starts from the decisions stored in the Brain. Widgets next to the chat show the sources it used and who is working. | **Brain.** Folders and files on the left, the same notes, decisions and projects as one network on the right, shared by all your agents. |
| ![Agent World: your agents as figures in a 3D office, one asks a question in a speech bubble](docs/images/agent-world.webp) | ![Wonder Talk: a voice call with a Wonderarc agent, Claude Code and Codex](docs/images/wonder-talk.webp) |
| **Agent World.** See at a glance who is working, who is waiting and who needs you. | **Wonder Talk.** One call with several agents. Whoever is speaking is highlighted. |

## Become a beta tester

Wonderarc is in beta. Sign up under **"Become a beta tester"** on [wonderarc.dev](https://wonderarc.dev).

| Plan | Monthly | Yearly |
|---|---|---|
| Pro | €15 | €156 |
| Max | €39 | €396 |
| Ultra | €89 | €948 |

No VAT charged (small business, §19 UStG).

**Founder seats 1–30:** the normal yearly plan plus a 20-minute setup call with us. No discount.

## Download

The latest signed and notarized build is always under [Releases](https://github.com/wonderarc-dev/Wonderarc/releases/latest), or directly: [Wonderarc for Mac](https://wonderarc.dev).

- macOS 13 or later, Apple Silicon (arm64)
- Signed with an Apple Developer ID and notarized by Apple
- Updates install from inside the app (account menu → "Restart to update")

### Verify your download

Each release lists the SHA-256 checksum of its files. In Terminal:

```bash
shasum -a 256 ~/Downloads/Wonderarc-*-arm64.dmg
```

The result must match the checksum in the release notes. (Releases up to 0.1.35 were published under the old name `Loop-*-arm64.dmg`.)

## Release notes

Every version is listed in [CHANGELOG.md](CHANGELOG.md). Each [release](https://github.com/wonderarc-dev/Wonderarc/releases) has its notes, the files and their checksums.

## Feedback

- **Bugs and feature requests:** [open an issue](https://github.com/wonderarc-dev/Wonderarc/issues/new/choose). Please do not paste passwords, API keys, tokens or private content.
- **Security issues:** please report them privately to team@wonderarc.dev instead of opening a public issue.

## What this repository is

This repository only publishes Wonderarc builds, checksums and release notes. The source code is not public, and this repository never contains keys, tokens or user data.

Wonderarc was previously called Loop. Old links to `loop-agents/loop` and `loopagents.app` redirect here and to wonderarc.dev.

---

Wonderarc GbR · [Legal notice](https://wonderarc.dev/impressum) · [Privacy](https://wonderarc.dev/datenschutz)
