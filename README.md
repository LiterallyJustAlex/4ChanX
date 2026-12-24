# 4chan X (personal build)

Upstream 4chan X 1.14.24.2 plus:

- **Right-click** a catalog thread to hide it (Shift+right-click for the normal menu).
- **Ctrl+Z** (Cmd+Z on Mac) unhides the most recently hidden threads, one per press, until you reload the page.

## Install on a new device

Open <https://raw.githubusercontent.com/LiterallyJustAlex/4ChanX/main/4chanx.user.js> with Tampermonkey installed, then
import `desktop-settings.json` in 4chan X Settings → Export/Import.

## Shipping a change

1. Edit `4chanx.user.js`.
2. Bump `@version` (e.g. `1.14.23.2.1` → `1.14.23.2.2`). Tampermonkey ignores changes without a version bump.
3. Commit and push to `main`.

Devices pick it up on Tampermonkey's next update check (daily by default), or right away via
Tampermonkey menu → *Check for userscript updates*.
