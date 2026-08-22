# Technical reproduction and workaround data for brave/brave-browser#55765

This is intended as a technical follow-up to the existing open Brave issue:

https://github.com/brave/brave-browser/issues/55765

I am not opening a duplicate issue because #55765 already describes the same primary symptom: YouTube showing the anti-adblock enforcement message while Brave Shields are active.

## Primary Brave/YouTube issue reproduced

On Brave Desktop / Windows, YouTube displayed the anti-adblock enforcement screen:

> Werbeblocker verstoßen gegen die YouTube-Nutzungsbedingungen

The message blocked normal video playback while Brave Shields filtering was active.

For a clean reproduction baseline, Brave built-in/default filtering remained enabled. Under optional filter lists, all optional blocker lists were disabled except **German website ad blocker / EasyList Germany**. The Experimental ad blocker and the other optional blocker lists were disabled.

This matches the primary symptom already reported in #55765.

## Working v6 workaround and source

I developed a narrowly scoped custom Brave scriptlet while isolating the failure. The final **playlist-safe v6** restores playback in my tested Brave setup and also avoids breaking normal YouTube same-tab/playlist SPA navigation.

Repository:
https://github.com/Skeiver/brave-youtube-scriptlet-v6

Release:
https://github.com/Skeiver/brave-youtube-scriptlet-v6/releases/tag/v6.0.0

Exact Brave scriptlet source:
https://github.com/Skeiver/brave-youtube-scriptlet-v6/blob/main/user-youtube-brave-playlist-safe-2026-08-22-v6.js

Installation / activation details:
https://github.com/Skeiver/brave-youtube-scriptlet-v6/blob/main/INSTALL.txt

Full technical report:
https://github.com/Skeiver/brave-youtube-scriptlet-v6/blob/main/BRAVE_REPORT.md

Chromium runtime/regression validation:
https://github.com/Skeiver/brave-youtube-scriptlet-v6/blob/main/CHROMIUM_TEST_REPORT.md

## What v6 does

The successful v6 workaround is intentionally narrow:

- it does not globally rewrite fetch/XHR responses;
- it leaves non-player requests untouched;
- request-body rewriting is limited to YouTube `/youtubei/v1/player` or `/player` endpoints;
- recovery is limited to two cooldown-controlled attempts;
- recovery is suppressed during `yt-navigate-start`;
- per-video recovery state is reset after SPA navigation;
- a 1600 ms stabilization window is used after `yt-navigate-finish`;
- anti-adblock/error renderers are treated as active only when they are actually visible;
- it avoids global `Promise.prototype.then` and `Map.prototype.has` hooks;
- its MutationObserver is limited to the YouTube app/player subtree;
- if media is already playing and a visible enforcement overlay remains, only that visible UI is hidden rather than reloading the player.

The targeted recovery contract uses the markers `lactmilli` and `channel`, together with `params=8AUB`, `lactMilliseconds`, `clientScreen=CHANNEL`, `#reloadxhr` on referer values, and disabling the two `network_machine` experiment flags during the recovery path.

## Important distinction: playlist finding is workaround-regression analysis

During development, an earlier workaround restored single-video playback but could break playlist/same-tab navigation. YouTube may retain stale hidden enforcement/error renderer nodes across SPA navigation. An earlier workaround treated DOM presence as an active failure and could therefore trigger `loadVideoById()` while the next playlist item was still initializing.

v6 fixed that regression by requiring actual visibility, suppressing recovery during navigation, resetting state per video, and waiting for the post-navigation grace period.

I am **not claiming that stale hidden DOM is the root cause of Brave issue #55765**. It is a separate engineering finding from developing the workaround, included because it identifies safeguards that prevent a YouTube-specific recovery mechanism from damaging playlist/SPA playback.

## Validation

The v6 runtime logic passed a Chromium 144 DevTools/CDP simulation harness with **21/21 tests passing**. The automated environment could not access live YouTube because access was administratively blocked, so this result is only runtime/regression validation.

The decisive live validation was performed in my real Brave browser. The final v6 was confirmed to work for:

- normal YouTube video playback;
- the tested anti-adblock failure state;
- same-tab video navigation;
- playlists and playlist transitions.

The test harness also verifies that non-player fetch/XHR requests remain untouched and that stale hidden anti-adblock DOM does not cause false recovery.

## Environment

Previously captured before a later Brave update:

- Windows 11 24H2, build 26100.9168
- Brave 1.93.129
- Chromium 151.0.7922.71
- 64-bit

The exact Brave build after the later update was not re-captured during the final successful v6 validation, so I am intentionally not presenting the older captured build as the current final version.

## Additional observations

During affected sessions, requests such as `/youtubei/v1/log_event`, `/api/stats/qoe`, and `/ptracking` could show `net::ERR_BLOCKED_BY_CLIENT` in DevTools. Playback could still work with some of these blocked, so I do not consider those console entries alone sufficient evidence of the root cause.

A previous broad fetch/XHR/response-manipulation approach could also produce a false YouTube offline state. This is why v6 deliberately avoids global response rewriting and limits request changes to targeted player recovery.

## Expected result

Brave Shields should block ads on YouTube without causing YouTube's anti-adblock enforcement screen to block normal video playback. Any YouTube-specific compatibility/recovery handling should remain scoped to player state and should not interfere with normal SPA/playlist navigation.

Reporter: **Skeiver**
https://github.com/Skeiver
