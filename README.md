# Wonderarc 

Loop is a desktop app for macOS (Apple Silicon) that keeps your agents in one place: Claude, Codex and your own Loop agents, a shared Brain, voice and background work.

**Website:** https://loopagents.app

## Download

The latest signed and notarized build is always under [Releases](https://github.com/loop-agents/loop/releases/latest).

- macOS 13 or later, Apple Silicon (arm64)
- Signed with an Apple Developer ID and notarized by Apple
- Updates install from inside the app (account menu → "Restart to update")

## Verify your download

Each release lists the SHA-256 checksum of its files. In Terminal:

```bash
shasum -a 256 ~/Downloads/Loop-*-arm64.dmg
```

The result must match the checksum in the release notes.

## What this repository is

This repository only publishes Loop builds, checksums and release notes. The source code is not public, and this repository never contains keys, tokens or user data.

## Security

Please report security issues privately to the address on https://loopagents.app instead of opening a public issue.
