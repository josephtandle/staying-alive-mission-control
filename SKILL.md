---
name: staying-alive-mission-control
description: Implements zero-downtime deployment for a local Next.js app on macOS launchd. Use when - deploying MC without downtime, building while server runs, zero-downtime local deploy. Trigger keywords - staying alive, zero downtime, mc-deploy, keep mission control running, deploy without restart.
---

# Staying Alive — Mission Control

Keep your Mission Control alive while rebuilding in the background and deploying with only one second of downtime. Works on macOS or Linux for when you are building Mission Control with Claude Code or OpenClaw.

This is the result of real frustration from not being able to work on an AI operating system while constantly building new features and pages in the background.

**What it solves:** Instead of killing your running server to build (20-30s of downtime every time), this pattern builds the new version while the old one keeps serving. Only the final restart takes ~2 seconds. If the deploy fails, your work is preserved automatically and you can retry without rebuilding.

## Overview

| Problem | Solution |
|---------|----------|
| `npm run build` requires killing the server (20-30s downtime) | Build while server runs, atomic symlink swap, ~2s restart |
| Build failure leaves server down | Preserve failed build, auto-rollback, `--retry` without rebuild |
| Manual multi-step restart sequence | Single `mc-deploy` command |

**Platform:** macOS + launchd (pattern adapts to Linux systemd). No nginx, no reverse proxy, no extra dependencies.

## Architecture

```
<deploy-root>/
  releases/
    20260324-143022/    # versioned builds
    20260324-150511/
  current -> releases/20260324-150511/   # atomic symlink
  staging-<pid>/        # temp assembly (removed after mv)
  deploy.log
  pending               # pointer to last failed build (for --retry)
```

**Flow:** Source build -> staging dir -> versioned release dir -> atomic symlink swap -> launchd restart -> health check -> cleanup old releases (keep 3).

## Instructions

### Step 1 -- Enable Standalone Output

Add `output: 'standalone'` to `next.config.js`. This makes Next.js produce a self-contained `server.js` that starts in ~2s instead of 20s via `npm run dev`.

```js
const nextConfig = {
  output: 'standalone',
  // ... rest of existing config
};
```

**Warning:** Native modules like `better-sqlite3` may need verification in the standalone output. After first build, confirm the server starts and all features work. If native modules are missing from `.next/standalone/node_modules/`, add them to `outputFileTracingIncludes` in `next.config.js`:

```js
experimental: {
  outputFileTracingIncludes: {
    '/**': ['./node_modules/better-sqlite3/**/*'],
  },
},
```

### Step 2 -- Create Deploy Directory

```bash
mkdir -p /path/to/mc-deploy/releases
```

### Step 3 -- Create the mc-deploy Script

Create the script below at a location on your PATH (e.g., `~/bin/mc-deploy`). Update the three path variables at the top.

```bash
#!/bin/bash
# mc-deploy -- Zero-downtime Mission Control deployment
# Usage: mc-deploy          -> build + deploy
#        mc-deploy --retry  -> re-deploy last failed build (no rebuild)

set -euo pipefail

MC_SRC="/path/to/mission-control"        # Next.js source directory
DEPLOY_ROOT="/path/to/mc-deploy"         # deploy directory
PLIST="$HOME/Library/LaunchAgents/your.plist"  # launchd plist
LOG="$DEPLOY_ROOT/deploy.log"
PENDING_FILE="$DEPLOY_ROOT/pending"

log() { echo "[mc-deploy] $*" | tee -a "$LOG"; }

if [[ "${1:-}" == "--retry" ]]; then
  if [[ ! -f "$PENDING_FILE" ]]; then
    log "ERROR: No pending build found. Run mc-deploy to build first."
    exit 1
  fi
  RELEASE_DIR=$(cat "$PENDING_FILE")
  [[ ! -d "$RELEASE_DIR" ]] && { log "ERROR: Pending build missing: $RELEASE_DIR"; rm -f "$PENDING_FILE"; exit 1; }
  log "Retrying deploy of preserved build: $RELEASE_DIR"
else
  VERSION=$(date +%Y%m%d-%H%M%S)
  RELEASE_DIR="$DEPLOY_ROOT/releases/$VERSION"
  STAGING_DIR="$DEPLOY_ROOT/staging-$$"

  log "Building v$VERSION (live server stays up during build)..."
  cd "$MC_SRC"
  rm -rf .next
  npm run build >> "$LOG" 2>&1 || { log "ERROR: Build failed. Source code is safe in $MC_SRC"; exit 1; }

  rm -rf "$STAGING_DIR" && mkdir -p "$STAGING_DIR"
  cp -R .next/standalone/. "$STAGING_DIR/"
  mkdir -p "$STAGING_DIR/.next/static"
  cp -R .next/static/. "$STAGING_DIR/.next/static/"
  [[ -d public ]] && cp -R public/. "$STAGING_DIR/public/"

  mv "$STAGING_DIR" "$RELEASE_DIR"
  echo "$RELEASE_DIR" > "$PENDING_FILE"
  log "Build complete -> $RELEASE_DIR"
fi

log "Swapping and restarting (~2s downtime)..."
ln -sfn "$RELEASE_DIR" "$DEPLOY_ROOT/current"
launchctl unload "$PLIST" 2>/dev/null || true
pkill -f "node.*mc-deploy/current/server.js" 2>/dev/null || true
sleep 1
launchctl load "$PLIST"

for i in $(seq 1 15); do
  curl -sf http://localhost:3000 > /dev/null 2>&1 && {
    rm -f "$PENDING_FILE"
    cd "$DEPLOY_ROOT/releases" && ls -1t | tail -n +4 | xargs rm -rf 2>/dev/null || true
    log "SUCCESS -- live at localhost:3000"
    exit 0
  }
  sleep 1
done

log "ERROR: Did not come up. Build preserved at: $RELEASE_DIR"
log "Run mc-deploy --retry to attempt restart without rebuilding."
PREV=$(ls -1t "$DEPLOY_ROOT/releases" 2>/dev/null | grep -v "$(basename "$RELEASE_DIR")" | head -1)
[[ -n "$PREV" ]] && {
  ln -sfn "$DEPLOY_ROOT/releases/$PREV" "$DEPLOY_ROOT/current"
  launchctl unload "$PLIST" 2>/dev/null || true && launchctl load "$PLIST"
  sleep 3
  curl -sf http://localhost:3000 > /dev/null 2>&1 && log "Rollback successful." || log "WARNING: Rollback also failed."
}
exit 1
```

Make it executable:

```bash
chmod +x ~/bin/mc-deploy
```

### Step 4 -- Update Launchd Plist

Replace the existing ProgramArguments and WorkingDirectory. Add EnvironmentVariables if not present.

**Before (dev mode):**
```xml
<key>ProgramArguments</key>
<array>
  <string>/opt/homebrew/bin/npm</string>
  <string>run</string>
  <string>dev</string>
</array>
<key>WorkingDirectory</key>
<string>/path/to/mission-control</string>
```

**After (standalone production):**
```xml
<key>ProgramArguments</key>
<array>
  <string>/opt/homebrew/bin/node</string>
  <string>/path/to/mc-deploy/current/server.js</string>
</array>
<key>WorkingDirectory</key>
<string>/path/to/mc-deploy/current</string>
<key>EnvironmentVariables</key>
<dict>
  <key>NODE_ENV</key>
  <string>production</string>
  <key>PORT</key>
  <string>3000</string>
  <key>HOSTNAME</key>
  <string>0.0.0.0</string>
</dict>
```

Then reload:

```bash
launchctl unload ~/Library/LaunchAgents/your.plist
launchctl load ~/Library/LaunchAgents/your.plist
```

### Step 5 -- Update Project CLAUDE.md

Replace any existing restart/rebuild protocol in the Mission Control project's CLAUDE.md with:

```
## Build Protocol

After making changes to Mission Control, deploy with:

    mc-deploy

This builds in the background (server stays live), swaps atomically, restarts with ~2s downtime.

If deploy fails, the build is preserved. Retry without rebuilding:

    mc-deploy --retry

DO NOT manually kill the server, run npm run build, or use launchctl directly.
Batch all changes first, then run mc-deploy once at the end.
```

### Step 6 -- First Deploy and Verification

Run `mc-deploy` and verify:

1. Build completes without errors
2. Server starts at localhost:3000
3. All pages load correctly (especially pages using native modules)
4. `deploy.log` shows SUCCESS

If native modules fail, see the `outputFileTracingIncludes` note in Step 1.

## Key Principles

| Principle | Detail |
|-----------|--------|
| Never kill to build | Build runs while old server is live |
| Never lose work on failure | Release dir preserved, `pending` pointer saved, `--retry` available |
| Single command | `mc-deploy` handles everything |
| No new dependencies | No nginx, no reverse proxy, just Node + launchd |
| Batch changes, deploy once | Make all edits first, run mc-deploy at the end |
| Keep 3 releases | Auto-cleanup of old releases, rollback always available |

## Rollback

Manual rollback to a previous release:

```bash
ls /path/to/mc-deploy/releases/   # see available versions
ln -sfn /path/to/mc-deploy/releases/20260324-143022 /path/to/mc-deploy/current
launchctl unload ~/Library/LaunchAgents/your.plist
launchctl load ~/Library/LaunchAgents/your.plist
```

## Adapting for Other Projects

This pattern works for any Next.js app on macOS launchd. Change:

1. `MC_SRC` -- path to the Next.js source
2. `DEPLOY_ROOT` -- where releases live
3. `PLIST` -- the launchd plist path
4. Port number in health check (default 3000)
5. `pkill` pattern to match your server.js path

For Linux systemd, replace `launchctl unload/load` with `systemctl restart <service>`.
