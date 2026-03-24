# Staying Alive — Mission Control

Keep your Mission Control alive while rebuilding in the background and deploying with only one second of downtime. Works on macOS or Linux for when you are building Mission Control with Claude Code or OpenClaw.

This is the result of real frustration from not being able to work on an AI operating system while constantly building new features and pages in the background.

## What it solves

Instead of killing your running server to build (20-30s of downtime every time), this pattern builds the new version while the old one keeps serving. Only the final restart takes ~2 seconds. If the deploy fails, your work is preserved automatically and you can retry without rebuilding.

| Problem | Solution |
|---------|----------|
| `npm run build` requires killing the server | Build while server runs, ~2s restart |
| Build failure leaves server down | Preserved build + `--retry` without rebuilding |
| Manual 6-step restart sequence | Single `mc-deploy` command |

## Install

```bash
mkdir -p ~/.claude/skills/staying-alive-mission-control
cp SKILL.md ~/.claude/skills/staying-alive-mission-control/SKILL.md
```

Then use `/staying-alive-mission-control` in any Claude Code session, or just describe the problem — it triggers automatically on phrases like "zero downtime deploy", "keep mission control running", or "build while server runs".

## Usage

Once installed, Claude Code will automatically apply this pattern when you're working on a local Next.js app managed by launchd. The skill walks through:

1. Adding `output: 'standalone'` to `next.config.js`
2. Creating a versioned deploy directory structure
3. Setting up the `mc-deploy` script
4. Updating the launchd plist to run the pre-built server
5. Updating your project's CLAUDE.md so the rule sticks across sessions

## Requirements

- macOS (launchd) or Linux (systemd — see adaptation notes in SKILL.md)
- Next.js app running via a process manager
- Node.js on PATH

## License

MIT
