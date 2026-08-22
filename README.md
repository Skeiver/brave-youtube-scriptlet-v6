# Brave YouTube Scriptlet v6

This repository contains the **playlist-safe v6** Brave custom scriptlet used to investigate a YouTube anti-adblock / playback compatibility issue in Brave Desktop.

## What this repository contains

- `user-youtube-brave-playlist-safe-2026-08-22-v6.js` — complete working v6 scriptlet source using the exact internal Brave scriptlet filename
- `INSTALL.txt` — exact Brave custom-scriptlet name, activation rule, disabled legacy rules, and diagnostics
- `CHROMIUM_TEST_REPORT.md` — validation summary for the v6 runtime logic
- `BRAVE_REPORT.md` — complete technical report intended for `brave/brave-browser`
- `BRAVE_ISSUE_BODY.md` — compact copy-ready GitHub issue body with links to all evidence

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

v6 was specifically designed to prevent the playlist/SPA regression seen in an earlier workaround. It:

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

Useful fields include:

- `loaded`
- `flagsPatched`
- `xhrWrapped`
- `fetchWrapped`
- `observerInstalled`
- `observerTarget`
- `navigating`
- `visibleAntiAdblock`
- `playerRequestRewrites`
- `recoveryAttempts`
- `successfulReloadCalls`
- `visualRecoveries`
- `playlistSafeResets`
- `lastEvent`
- `lastError`

## Validation status

The v6 runtime logic passed a Chromium 144 DevTools/CDP simulation harness with **21/21 tests passing**. Direct live YouTube access from that test environment was administratively blocked, so the decisive live validation came from the reporter's real Brave installation, where v6 was confirmed to work for both normal videos and playlists.

The exact current Brave build after the user's update was not re-captured during the final successful validation. A previously captured environment before the update was Brave `1.93.129` / Chromium `151.0.7922.71` on Windows 11 24H2, so the report keeps that distinction explicit instead of presenting it as the final current build.

## Brave report files

Full technical report:

https://github.com/Skeiver/brave-youtube-scriptlet-v6/blob/main/BRAVE_REPORT.md

Copy-ready issue body:

https://github.com/Skeiver/brave-youtube-scriptlet-v6/blob/main/BRAVE_ISSUE_BODY.md

## Reporter

GitHub user: **Skeiver**

https://github.com/Skeiver
