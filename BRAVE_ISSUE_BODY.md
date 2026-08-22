# YouTube anti-adblock enforcement with Brave Shields; targeted v6 workaround restores playback and preserves playlist/SPA navigation

## Description

On Brave Desktop / Windows, YouTube can display the anti-adblock enforcement screen while Brave Shields filtering is active:

> Werbeblocker verstoßen gegen die YouTube-Nutzungsbedingungen

The message blocks normal video playback.

I reproduced the problem with Brave's built-in/default filtering enabled and a reduced optional-filter baseline where only **German website ad blocker / EasyList Germany** remained enabled. Experimental ad blocker and the other optional blocker lists were disabled for this clean baseline.

I developed a narrowly scoped Brave custom scriptlet to isolate and work around the failure. The final **playlist-safe v6** restores playback in my tested Brave setup and avoids the playlist/SPA regression seen in earlier workaround versions.

## Steps to reproduce

1. Use Brave Desktop on Windows x64.
2. Keep Brave built-in/default Shields filtering enabled.
3. Disable optional blocker lists except **German website ad blocker / EasyList Germany**.
4. Keep Experimental ad blocker disabled for this clean baseline.
5. Open YouTube and play videos normally.
6. In an affected session, YouTube displays its anti-adblock enforcement UI and blocks playback.

## Actual result

YouTube presents the anti-adblock enforcement screen while Brave Shields filtering is active and prevents normal playback.

During diagnosis I also observed blocked requests such as `/youtubei/v1/log_event`, `/api/stats/qoe`, and `/ptracking` showing `net::ERR_BLOCKED_BY_CLIENT`. Playback can still succeed while some of those requests are blocked, so these console entries are not treated as proof of root cause.

## Expected result

Brave Shields should block ads on YouTube without causing YouTube's anti-adblock enforcement screen to block normal video playback.

## Reproduces how often

Intermittent issue in the affected Brave sessions.

## Brave version / environment

Previously captured reproduction environment before a later Brave update:

- Brave 1.93.129
- Chromium 151.0.7922.71
- Windows 11 24H2, build 26100.9168
- 64-bit

The exact Brave build after the later update was not re-captured during final v6 validation. I am intentionally not presenting the older captured build as the current final version.

## Working v6 technical evidence

Repository:
https://github.com/Skeiver/brave-youtube-scriptlet-v6

Release v6.0.0:
https://github.com/Skeiver/brave-youtube-scriptlet-v6/releases/tag/v6.0.0

Exact Brave scriptlet source:
https://github.com/Skeiver/brave-youtube-scriptlet-v6/blob/main/user-youtube-brave-playlist-safe-2026-08-22-v6.js

Installation / activation details:
https://github.com/Skeiver/brave-youtube-scriptlet-v6/blob/main/INSTALL.txt

Full technical report:
https://github.com/Skeiver/brave-youtube-scriptlet-v6/blob/main/BRAVE_REPORT.md

Chromium runtime/regression validation:
https://github.com/Skeiver/brave-youtube-scriptlet-v6/blob/main/CHROMIUM_TEST_REPORT.md

## What the successful v6 workaround changes

The v6 implementation is deliberately narrow:

- no global fetch/XHR response rewriting;
- non-player requests pass through untouched;
- request-body rewriting is limited to YouTube `/youtubei/v1/player` and `/player` endpoints;
- recovery is limited to two cooldown-controlled attempts;
- recovery is suppressed during `yt-navigate-start`;
- state is reset per video ID;
- a 1600 ms stabilization window is used after `yt-navigate-finish`;
- anti-adblock/error renderers are treated as active only when actually visible;
- no global `Promise.prototype.then` or `Map.prototype.has` hooks;
- MutationObserver scope is limited to the YouTube app/player subtree;
- if media is already playing and a visible enforcement overlay remains, only that visible UI is hidden rather than reloading the player.

The targeted recovery path uses `lactmilli` and `channel`, together with `params=8AUB`, `lactMilliseconds`, `clientScreen=CHANNEL`, `#reloadxhr` on referer values, and disables `all_web_enable_network_machine` and `all_web_network_machine_raw_request` during recovery.

## Playlist/SPA regression finding

An earlier workaround restored single-video playback but could break same-tab playlist navigation. YouTube can retain stale hidden enforcement/error renderer nodes across SPA navigation. Treating DOM presence alone as an active failure could trigger `loadVideoById()` while the next playlist item was still initializing.

v6 avoids this by requiring actual visibility, suppressing recovery during navigation, resetting state per video, and waiting for the post-navigation grace period.

This stale-DOM finding is **not claimed to be the root cause of the Brave anti-adblock issue**. It is an engineering finding from developing the workaround and documents safeguards needed to avoid breaking YouTube playlist/SPA behavior.

## Validation

The v6 runtime logic passed a Chromium 144 DevTools/CDP simulation harness with **21/21 tests passing**. Direct live YouTube access from that automated environment was administratively blocked, so the harness validates runtime logic, request scoping, event ordering, and simulated SPA/player behavior rather than serving as live-site proof.

The decisive live validation was performed in my real Brave browser. The final v6 was confirmed to work for:

- normal YouTube video playback;
- the tested anti-adblock failure state;
- same-tab video navigation;
- playlists and playlist transitions.

Reporter: **Skeiver**
https://github.com/Skeiver
