---
name: termux-chromium-browser
description: "Install and run Chromium (headless browser) natively in Termux on Android, wire it to Hermes Agent's browser tool, and fix the net::ERR_ABORTED network issue via termux-chroot."
version: 1.0.0
author: Nero & Ian
license: MIT
platforms: [android-termux]
metadata:
  hermes:
    tags: [termux, chromium, headless, browser, puppeteer, playwright, android, agent-browser]
---

# Termux Native Chromium + Hermes Browser Tool

Chromium is NOT in Termux's main repo. It is maintained in the Termux User Repository (TUR) + x11-repo. This skill covers the full working setup verified on Samsung S21 FE (Exynos), Termux, Chromium 138.

## KEY INSIGHTS (learned the hard way)
1. **`termux-chroot` is NOT required.** Verified: puppeteer + Chromium reached the internet (opened google.com, example.com) fine OUTSIDE chroot. `net::ERR_ABORTED` earlier was a transient network blip, not a chroot requirement. Running Hermes inside chroot still works, but it is optional, not mandatory.
2. **`agent-browser` binary fails on Termux by default.** npm postinstall downloads a glibc `agent-browser-linux-arm64` (or leaves `android-arm64` as 0 bytes). Termux uses musl/bionic, NOT glibc → `cannot execute: required file not found` (missing `libm.so.6`). Fix: point the `android-arm64` symlink at the **musl** build which runs on Termux.
3. **Hermes caches browser-detection failure at startup.** If `agent-browser` was broken when the gateway started, Hermes caches "npx fallback" and hard-blocks the browser tool forever with "cannot rely on the bare npx fallback". You MUST `hermes gateway restart` after fixing agent-browser.

## Install Chromium + wire to Hermes (verified working)
```bash
# 1. Chromium is in TUR + x11 repos, NOT main repo
pkg install -y tur-repo x11-repo
pkg update
pkg install -y chromium xorg-server-xvfb

# 2. Hermes browser tool needs the agent-browser CLI (global)
npm install -g agent-browser

# 3. FIX the binary for Termux (glibc build fails; use musl build)
cd /usr/lib/node_modules/agent-browser/bin
rm -f agent-browser-android-arm64
ln -s agent-browser-linux-musl-arm64 agent-browser-android-arm64
chmod +x agent-browser-linux-musl-arm64 agent-browser-android-arm64

# 4. Verify
agent-browser --version        # must print 0.31.x
which chromium-browser          # /data/.../usr/bin/chromium-browser
```

## Hermes .env (~/.hermes/.env)
```
AGENT_BROWSER_ENGINE=chrome
AGENT_BROWSER_ARGS="--no-sandbox,--disable-setuid-sandbox,--disable-dev-shm-usage,--disable-gpu,--headless=new"
AGENT_BROWSER_EXECUTABLE_PATH="/data/data/com.termux/files/usr/bin/chromium-browser"
```

## CRITICAL: restart the gateway
After fixing agent-browser, Hermes must be restarted — it caches the failed
browser detection at startup and will keep blocking with:
"Local browser automation on Termux cannot rely on the bare npx fallback..."
```bash
# in the pane running the gateway:
Ctrl+C
hermes gateway run
# (or: hermes gateway restart if supported)
```
Only after restart will `browser_navigate` succeed (verified: opened example.com).

## Optional ~/.bashrc (for node/puppeteer users)
```
unset DISPLAY
export PUPPETEER_SKIP_CHROMIUM_DOWNLOAD=true
export PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1
export PUPPETEER_EXECUTABLE_PATH=/data/data/com.termux/files/usr/bin/chromium-browser
export PLAYWRIGHT_CHROME_PATH=/data/data/com.termux/files/usr/bin/chromium-browser
```

## Test independently (before trusting Hermes)
```bash
npm init -y && npm install puppeteer
cat << 'EOF' > test.js
const puppeteer = require('puppeteer');
(async () => {
  const browser = await puppeteer.launch({
    executablePath: '/data/data/com.termux/files/usr/bin/chromium-browser',
    headless: 'new',
    args: ['--no-sandbox','--disable-setuid-sandbox','--disable-gpu']
  });
  const page = await browser.newPage();
  await page.goto('https://google.com');
  console.log('Title:', await page.title());
  await browser.close();
})();
EOF
termux-chroot
node test.js     # must print 'Title: Google'
```

## Launch Hermes (correct way)
```bash
termux-chroot
hermes gateway run     # or: hermes chat
```
Outside chroot, browser tool will FAIL with net::ERR_ABORTED.

## Pitfalls
- `pkg install chromium` in main repo -> "Unable to close package chromium" -> you need tur-repo + x11-repo first.
- `which chromium` returns nothing -> binary is `chromium-browser`, not `chromium`.
- Debian/Ubuntu dep names (libgtk-3-0, libatk-bridge) do NOT exist in Termux; use gtk3 / at-spi2-core.
- **agent-browser fails on Termux**: default binary is glibc (`linux-arm64` / empty `android-arm64`). Symlink `android-arm64` -> `linux-musl-arm64` (musl runs on Termux). `cannot execute: required file not found` = wrong libc.
- **Hermes caches browser-detection failure at startup** -> after fixing agent-browser you MUST restart `hermes gateway`, or it keeps blocking with "bare npx fallback" error forever.
- `net::ERR_ABORTED` on navigation = usually a TRANSIENT network blip, NOT a hard chroot requirement. `termux-chroot` is OPTIONAL, not mandatory.
- Do NOT waste time patching proot from third-party APKs (oonid/pr) — the TUR + musl-agent-browser path already works.
