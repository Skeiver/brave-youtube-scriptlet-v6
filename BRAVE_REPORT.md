# Brave technical report: YouTube anti-adblock enforcement with Shields active

**Report date:** 22 August 2026

**Reporter:** Skeiver — https://github.com/Skeiver

**Canonical v6 repository:** https://github.com/Skeiver/brave-youtube-scriptlet-v6

## Primary issue

On Brave Desktop / Windows, YouTube can display its anti-adblock enforcement screen while Brave Shields filtering is active:

> Werbeblocker verstoßen gegen die YouTube-Nutzungsbedingungen

The enforcement UI blocks normal video playback.

For a clean reproduction baseline:

- Brave built-in/default Shields filtering remained enabled;
- only **German website ad blocker / EasyList Germany** remained enabled under optional filter lists;
- **Experimental ad blocker** was disabled;
- the other optional blocker lists were disabled.

## Steps to reproduce

1. Use Brave Desktop on Windows x64.
2. Keep Brave built-in/default Shields filtering enabled.
3. Disable optional blocker lists except **German website ad blocker / EasyList Germany**.
4. Keep **Experimental ad blocker** disabled.
5. Open YouTube and play videos normally.
6. In an affected session, YouTube presents the anti-adblock enforcement screen and blocks playback.

## Actual result

YouTube can present anti-adblock enforcement while Brave Shields filtering is active, preventing normal playback.

During affected sessions, requests such as `/youtubei/v1/log_event`, `/api/stats/qoe`, and `/ptracking` could show `net::ERR_BLOCKED_BY_CLIENT` in DevTools. Playback can still succeed while some of those requests remain blocked, so those console entries alone are not treated as proof of root cause.

## Expected result

Brave Shields should block ads on YouTube without causing YouTube's anti-adblock enforcement screen to block normal video playback.

## Reproducibility

Intermittent in affected Brave sessions.

The final live validation did not independently test Shields-disabled, Rewards-disabled, or latest-Chrome comparison states, so no unsupported claim is made for those conditions.

## Environment

Previously captured reproduction environment before a later Brave update:

- Brave 1.93.129
- Chromium 151.0.7922.71
- Windows 11 24H2, build 26100.9168
- 64-bit

The exact Brave build after the later update was not re-captured during final v6 validation. The older captured build is therefore retained only as historical reproduction context and is not presented as the current final version.

## Working v6 workaround

Release:
https://github.com/Skeiver/brave-youtube-scriptlet-v6/releases/tag/v6.0.0

Exact Brave scriptlet source:
https://github.com/Skeiver/brave-youtube-scriptlet-v6/blob/main/user-youtube-brave-playlist-safe-2026-08-22-v6.js

Documentation / setup:
https://github.com/Skeiver/brave-youtube-scriptlet-v6/blob/main/README.md

Exact installation instructions:
https://github.com/Skeiver/brave-youtube-scriptlet-v6/blob/main/INSTALL.txt

Chromium runtime/regression validation:
https://github.com/Skeiver/brave-youtube-scriptlet-v6/blob/main/CHROMIUM_TEST_REPORT.md

Copy-ready standalone Brave issue body:
https://github.com/Skeiver/brave-youtube-scriptlet-v6/blob/main/BRAVE_ISSUE_BODY.md

## Why v6 is useful technical evidence

The final **playlist-safe v6** restores playback in the reporter's tested Brave setup while deliberately minimizing interference with unrelated YouTube traffic and SPA behavior.

The implementation:

- does not globally rewrite fetch/XHR responses;
- leaves non-player fetch/XHR requests untouched;
- limits request-body rewriting to YouTube `/youtubei/v1/player` or `/player` endpoints;
- uses at most two cooldown-controlled recovery attempts;
- suppresses recovery during `yt-navigate-start`;
- resets recovery state for each video ID;
- waits 1600 ms after `yt-navigate-finish` before evaluating recovery;
- requires anti-adblock/error renderers to be actually visible rather than merely present in the DOM;
- avoids global `Promise.prototype.then` and `Map.prototype.has` hooks;
- avoids a whole-document `characterData` observer;
- observes only the YouTube app/player subtree;
- if media is already active and a visible enforcement overlay remains, hides only that visible enforcement/error UI rather than reloading the player;
- keeps SSAP skipping isolated from normal playback.

## Narrow recovery contract used by v6

The targeted recovery path uses:

- `lactmilli`, then `channel`
- `params = 8AUB`
- `lactMilliseconds = Date.now()`
- `clientScreen = CHANNEL`
- `#reloadxhr` on referer values
- `all_web_enable_network_machine = false`
- `all_web_network_machine_raw_request = false`

These changes are intentionally scoped to player recovery rather than broadly rewriting YouTube traffic.

## Playlist / SPA regression discovered during development

An earlier workaround restored single-video playback but could break same-tab playlist/SPA navigation. The next playlist item could remain at `0:00 / 0:00` or `0:00 / <duration>` because YouTube can retain stale hidden enforcement/error renderer nodes across SPA navigation.

The earlier workaround checked DOM presence rather than actual visibility and could therefore trigger `loadVideoById()` while the next playlist item was still initializing.

v6 fixed that workaround regression by combining:

- actual-visibility checks;
- suppression during `yt-navigate-start`;
- per-video state reset;
- a 1600 ms post-navigation stabilization window.

**Important:** this stale-DOM finding is **not claimed to be the root cause of the Brave anti-adblock issue**. It is an engineering finding from developing the workaround and is included because it identifies safeguards that prevent a YouTube-specific recovery mechanism from damaging playlist/SPA playback.

## Validation

The final v6 runtime logic passed a Chromium 144 DevTools/CDP simulation harness with **21/21 tests passing**.

The automated environment could not access live YouTube because access was administratively blocked. The harness result therefore validates runtime behavior, event ordering, request scoping, recovery safeguards, and simulated SPA/player behavior; it is not presented as direct live-site proof.

The decisive live validation came from the reporter's real Brave browser. The reporter confirmed that final v6 works for:

- normal videos;
- the tested anti-adblock failure state;
- same-tab video navigation;
- playlists and playlist transitions.

Key regression checks include:

- normal single-video startup does not call false recovery;
- stale hidden anti-adblock renderers are ignored;
- playlist video changes do not trigger false `loadVideoById()` recovery;
- recovery is blocked during SPA navigation;
- visible enforcement UI plus active media is handled without player reload;
- genuinely blocked/inactive media can enter the narrow recovery path;
- non-player fetch/XHR requests remain untouched.

## False-offline regression avoided

Earlier broad fetch/XHR/response manipulation could cause a false YouTube offline state. v6 therefore intentionally avoids global response rewriting and restricts network changes to the targeted player recovery path.

## Diagnostic object exposed by v6

```js
globalThis.__YT_BRAVE_PLAYLIST_SAFE_V6_DIAG__
```

This exposes current navigation/recovery state without requiring global response rewriting.

## Reporter

**Skeiver** — https://github.com/Skeiver

**Report date:** 22 August 2026
