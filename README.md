# Wonderarc

Wonderarc is a desktop app for macOS (Apple Silicon) that keeps your AI agents in one place: Claude Code, Codex and your own agents, a shared Brain that remembers your work, voice, and agents that keep working in the background.

**Website:** https://wonderarc.dev

## Download

The latest signed and notarized build is always under [Releases](https://github.com/wonderarc-dev/Wonderarc/releases/latest), or directly: [Wonderarc for Mac](https://wonderarc.dev).

- macOS 13 or later, Apple Silicon (arm64)
- Signed with an Apple Developer ID and notarized by Apple
- Updates install from inside the app (account menu → "Restart to update")

## Verify your download

Each release lists the SHA-256 checksum of its files. In Terminal:

```bash
shasum -a 256 ~/Downloads/Wonderarc-*-arm64.dmg
```

The result must match the checksum in the release notes. (Releases up to 0.1.35 were published under the old name `Loop-*-arm64.dmg`.)

## What this repository is

This repository only publishes Wonderarc builds, checksums and release notes. The source code is not public, and this repository never contains keys, tokens or user data.

Wonderarc was previously called Loop. Old links to `loop-agents/loop` and `loopagents.app` redirect here and to wonderarc.dev.

## Security

Please report security issues privately to team@wonderarc.dev instead of opening a public issue.

---

Wonderarc GbR · [Legal notice](https://wonderarc.dev/impressum) · [Privacy](https://wonderarc.dev/datenschutz)
