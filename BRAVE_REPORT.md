# Brave report: YouTube anti-adblock playback failure and playlist/SPA regression

Reporter: **Skeiver** — https://github.com/Skeiver

Canonical v6 repository: https://github.com/Skeiver/brave-youtube-scriptlet-v6

## Description

On Brave Desktop / Windows, YouTube displayed the anti-adblock enforcement screen:

> Werbeblocker verstoßen gegen die YouTube-Nutzungsbedingungen

The problem was isolated with a reduced Brave filter baseline. Optional blocker lists were disabled except **German website ad blocker / EasyList Germany**. Brave's built-in/default Shields filtering remained enabled.

During debugging, a workaround restored normal playback, but an earlier version introduced a second issue during YouTube SPA/playlist navigation: the next playlist item could become stuck at `0:00 / 0:00` or `0:00 / <duration>` with a black player and no playback.

The final **playlist-safe v6** resolves both the anti-adblock state and the playlist regression in the reporter's Brave setup.

## Full working v6 source

Exact Brave scriptlet source:

https://github.com/Skeiver/brave-youtube-scriptlet-v6/blob/main/user-youtube-brave-playlist-safe-2026-08-22-v6.js

Documentation / setup:

https://github.com/Skeiver/brave-youtube-scriptlet-v6/blob/main/README.md

Exact installation instructions:

https://github.com/Skeiver/brave-youtube-scriptlet-v6/blob/main/INSTALL.txt

Validation report:

https://github.com/Skeiver/brave-youtube-scriptlet-v6/blob/main/CHROMIUM_TEST_REPORT.md

Copy-ready Brave issue body:

https://github.com/Skeiver/brave-youtube-scriptlet-v6/blob/main/BRAVE_ISSUE_BODY.md

## Root cause found during workaround debugging

The playlist regression was caused by treating an old anti-adblock/error renderer that still existed in YouTube's SPA DOM as if it were still visible. That false positive could trigger a recovery during normal `yt-navigate-start` / playlist transition and call `loadVideoById()` while the next video was still initializing.

The working v6 addresses this by:

- considering an anti-adblock renderer active only when it is actually visible (`hidden`, `aria-hidden`, `checkVisibility`, computed `display`, `visibility`, `opacity`, client rects and element size are checked);
- suppressing recovery while YouTube SPA navigation is in progress;
- adding a 1600 ms grace period after `yt-navigate-finish`;
- resetting recovery state for every new video ID;
- avoiding global `Promise.prototype.then` and `Map.prototype.has` hooks;
- avoiding a whole-document `characterData` observer;
- observing only the YouTube page/player subtree (`#page-manager`, `ytd-watch-flexy`, or `ytd-app`);
- limiting fetch/XHR request-body rewriting to YouTube `/youtubei/v1/player` or `/player` endpoints;
- not rewriting responses globally;
- leaving non-player requests untouched;
- limiting recovery to two attempts with cooldown;
- if media is already active and a visible enforcement overlay remains, hiding only the visible enforcement/error node rather than reloading the player.

## Narrow recovery contract used by v6

The targeted recovery path uses:

- `lactmilli`, then `channel`
- `params = 8AUB`
- `lactMilliseconds = Date.now()`
- `clientScreen = CHANNEL`
- `#reloadxhr` on referer values
- `all_web_enable_network_machine = false`
- `all_web_network_machine_raw_request = false`

These changes are intentionally scoped to the player-recovery path rather than broadly rewriting YouTube traffic or responses.

## Steps to reproduce the original problem

1. Use Brave Desktop on Windows x64.
2. Keep Brave's built-in/default Shields filtering enabled.
3. For a clean optional-filter baseline, disable optional blocker lists except **German website ad blocker / EasyList Germany**.
4. Open YouTube and play videos normally.
5. In an affected session, YouTube presents the anti-adblock enforcement screen and blocks normal playback.
6. With the earlier v5 workaround, enter a playlist and switch entries in the same tab.
7. The next playlist item can remain at `0:00 / 0:00` or `0:00 / <duration>` because stale hidden enforcement DOM can trigger an unnecessary recovery during SPA navigation.
8. With playlist-safe v6, normal videos and playlist navigation work in the reporter's Brave setup.

## Actual result

- YouTube can present the anti-adblock enforcement screen while Brave Shields filtering is active.
- A workaround that checks only for DOM presence can additionally interfere with YouTube SPA/playlist navigation because stale hidden enforcement/error renderers can remain in the DOM.

## Expected result

Brave Shields should handle YouTube filtering without triggering the enforcement screen. Any YouTube-specific compatibility handling should distinguish a currently visible enforcement failure from a stale hidden SPA DOM node and should not interfere with normal playlist navigation.

## Validation

The final v6 runtime logic passed a Chromium 144 DevTools/CDP simulation harness with **21/21 tests passing**. The automated environment could not access live YouTube because access was administratively blocked, so the harness result is presented as runtime/regression validation rather than direct live-site proof.

The decisive live validation came from the reporter's real Brave browser. The reporter confirmed that v6 works for both normal videos and playlists.

Key regression checks include:

- normal single-video startup does not call false recovery;
- stale hidden anti-adblock renderers are ignored;
- playlist video changes do not trigger false `loadVideoById()` recovery;
- recovery is blocked during SPA navigation;
- visible enforcement UI plus active media is handled without player reload;
- genuinely blocked/inactive media can enter the narrow recovery path;
- non-player fetch/XHR requests remain untouched.

## Environment

Previously captured environment before a later Brave update:

- Windows 11 24H2, build 26100.9168
- Brave 1.93.129
- Chromium 151.0.7922.71
- 64-bit

The exact Brave build after the later update was not re-captured during final v6 validation. This distinction is intentional so the report does not present the older captured build as the final current version.

## Suggested Brave-side fix direction

Please consider the same state-safety principles in YouTube-specific Shields compatibility handling:

1. distinguish visible enforcement UI from stale hidden SPA DOM nodes;
2. do not trigger recovery during `yt-navigate-start`;
3. add a short post-navigation stabilization window;
4. scope any request interception to YouTube player requests only;
5. avoid broad prototype hooks that affect unrelated YouTube asynchronous code;
6. reset recovery state whenever the video ID changes.

## Diagnostic object exposed by v6

```js
globalThis.__YT_BRAVE_PLAYLIST_SAFE_V6_DIAG__
```

This exposes the current navigation/recovery state without requiring global response rewriting.
