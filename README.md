# Brave YouTube Scriptlet v6

This repository contains the **playlist-safe v6** Brave custom scriptlet and the complete standalone technical report for a YouTube anti-adblock / playback compatibility issue in Brave Desktop.

## Brave report status

This repository is prepared for a **standalone new Brave issue**. It is not structured as a comment or follow-up to another issue.

Standalone Brave issue body:
https://github.com/Skeiver/brave-youtube-scriptlet-v6/blob/main/BRAVE_ISSUE_BODY.md

Full technical report:
https://github.com/Skeiver/brave-youtube-scriptlet-v6/blob/main/BRAVE_REPORT.md

## What this repository contains

- `user-youtube-brave-playlist-safe-2026-08-22-v6.js` — complete working v6 scriptlet source using the exact internal Brave scriptlet filename
- `INSTALL.txt` — exact Brave custom-scriptlet name, activation rule, disabled legacy rules, and diagnostics
- `CHROMIUM_TEST_REPORT.md` — validation summary for the v6 runtime logic
- `BRAVE_REPORT.md` — complete standalone technical report
- `BRAVE_ISSUE_BODY.md` — compact standalone body for a new `brave/brave-browser` issue
- `.github/workflows/publish-v6-release.yml` — release workflow for the v6 JavaScript asset

## Release

v6.0.0:
https://github.com/Skeiver/brave-youtube-scriptlet-v6/releases/tag/v6.0.0

## Brave baseline used for the successful test

Brave built-in/default filtering remained enabled. Under **optional filter lists**, all optional blocker lists were disabled except:

- **German website ad blocker / EasyList Germany**

The experimental ad blocker and the other optional lists were disabled for the clean baseline.

## Scriptlet identity

Brave custom scriptlet name:

```text
youtube-brave-playlist-safe-2026-08-22-v6
```

Internal scriptlet filename and canonical source file in this repository:

```text
user-youtube-brave-playlist-safe-2026-08-22-v6.js
```

Activation rule:

```text
www.youtube.com##+js(user-youtube-brave-playlist-safe-2026-08-22-v6.js)
```

Only v6 should be active. Earlier custom YouTube scriptlets should remain disabled.

## Main v6 changes

v6 was designed to recover the tested anti-adblock failure without introducing the playlist/SPA regression seen in an earlier workaround. It:

- checks whether anti-adblock/error renderers are **actually visible**, not merely present in the DOM;
- cancels recovery during `yt-navigate-start`;
- resets state on `yt-navigate-finish` and waits a 1600 ms stabilization grace period;
- avoids global `Promise.prototype.then` and `Map.prototype.has` hooks;
- avoids a whole-document `characterData` observer;
- limits the MutationObserver to the YouTube app/player subtree;
- limits request-body rewriting to `/youtubei/v1/player` and `/player` on YouTube hosts;
- does not rewrite fetch/XHR responses;
- leaves non-player fetch/XHR requests untouched;
- uses at most two recovery attempts with cooldown;
- if media is already active and a visible enforcement overlay remains, hides only the visible enforcement/error node instead of reloading the player;
- keeps SSAP ad skipping isolated from normal content playback.

### Important distinction

The stale hidden SPA DOM behavior documented in this repository was discovered while fixing an **earlier workaround regression**. It is **not claimed to be the root cause of the Brave anti-adblock issue**. It is included because it defines safeguards that prevent a recovery mechanism from breaking normal YouTube playlist/SPA navigation.

## Recovery contract used by v6

The narrow recovery path uses:

- markers: `lactmilli`, then `channel`
- `params = 8AUB`
- `lactMilliseconds = Date.now()`
- `clientScreen = CHANNEL`
- `#reloadxhr` on referer values
- `all_web_enable_network_machine = false`
- `all_web_network_machine_raw_request = false`

These changes are applied only in the targeted player-recovery path.

## Diagnostics

Open DevTools Console on YouTube and inspect:

```js
globalThis.__YT_BRAVE_PLAYLIST_SAFE_V6_DIAG__
```

Useful fields include `loaded`, `flagsPatched`, `xhrWrapped`, `fetchWrapped`, `observerInstalled`, `observerTarget`, `navigating`, `visibleAntiAdblock`, `playerRequestRewrites`, `recoveryAttempts`, `successfulReloadCalls`, `visualRecoveries`, `playlistSafeResets`, `lastEvent`, and `lastError`.

## Validation status

The v6 runtime logic passed a Chromium 144 DevTools/CDP simulation harness with **21/21 tests passing**. Direct live YouTube access from that test environment was administratively blocked, so the harness validates the runtime/recovery logic rather than serving as direct live-site proof.

The decisive live validation came from the reporter's real Brave installation, where v6 was confirmed to work for normal videos and playlists.

The exact current Brave build after the later update was not re-captured during final successful validation. A previously captured environment before the update was Brave `1.93.129` / Chromium `151.0.7922.71` on Windows 11 24H2, so the report keeps that distinction explicit instead of presenting it as the final current build.

## Reporter

GitHub user: **Skeiver**
https://github.com/Skeiver
