# YouTube anti-adblock playback failure with Shields; stale error DOM breaks SPA/playlist navigation

## Description

On Brave Desktop / Windows, YouTube displayed the anti-adblock enforcement screen (`Werbeblocker verstoßen gegen die YouTube-Nutzungsbedingungen`) while Brave Shields filtering was active.

The issue was isolated with a clean optional-filter baseline: Brave built-in/default filtering remained enabled and only **German website ad blocker / EasyList Germany** remained enabled under optional lists.

During debugging, an earlier workaround restored single-video playback but introduced a playlist/SPA regression: the next playlist item could become stuck at `0:00 / 0:00` or `0:00 / <duration>` because stale hidden enforcement/error DOM from the previous video was interpreted as a current visible failure.

The final **playlist-safe v6** resolves both the anti-adblock state and this playlist regression in the reporter's Brave setup.

## Full v6 source and technical evidence

Repository:
https://github.com/Skeiver/brave-youtube-scriptlet-v6

Exact Brave scriptlet source:
https://github.com/Skeiver/brave-youtube-scriptlet-v6/blob/main/user-youtube-brave-playlist-safe-2026-08-22-v6.js

Full technical report:
https://github.com/Skeiver/brave-youtube-scriptlet-v6/blob/main/BRAVE_REPORT.md

Installation / activation details:
https://github.com/Skeiver/brave-youtube-scriptlet-v6/blob/main/INSTALL.txt

Chromium validation report:
https://github.com/Skeiver/brave-youtube-scriptlet-v6/blob/main/CHROMIUM_TEST_REPORT.md

## Root cause found

The earlier playlist regression came from checking for enforcement/error DOM presence rather than actual visibility. YouTube can retain stale hidden renderer nodes across same-tab SPA navigation. Triggering recovery from those nodes during `yt-navigate-start` can interfere with initialization of the next playlist item.

v6 fixes this by:

- checking actual visibility rather than DOM presence alone;
- suppressing recovery during `yt-navigate-start`;
- resetting per-video state and waiting 1600 ms after `yt-navigate-finish`;
- avoiding broad `Promise.prototype.then` and `Map.prototype.has` hooks;
- limiting MutationObserver scope to YouTube app/player DOM;
- limiting request-body rewriting to `/youtubei/v1/player` and `/player` on YouTube hosts;
- not rewriting responses globally;
- leaving non-player fetch/XHR requests untouched;
- limiting recovery to two cooldown-controlled attempts;
- hiding only the visible enforcement UI if media is already playing rather than reloading the player.

The narrow recovery contract uses `lactmilli` / `channel`, `params=8AUB`, `lactMilliseconds`, `clientScreen=CHANNEL`, `#reloadxhr`, and disables the two `network_machine` experiment flags in the targeted recovery path.

## Validation

The v6 runtime logic passed a Chromium 144 DevTools/CDP simulation harness with **21/21 tests passing**. Direct live YouTube access from that automated environment was administratively blocked, so this is explicitly runtime/regression validation rather than direct live-site proof.

The decisive live validation came from the reporter's real Brave installation: v6 was confirmed to work for both normal videos and playlists.

## Environment

Previously captured before a later Brave update:

- Windows 11 24H2, build 26100.9168
- Brave 1.93.129
- Chromium 151.0.7922.71
- 64-bit

The exact Brave build after the later update was not re-captured during final v6 validation and is therefore not falsely claimed as the current build.

## Expected result

Brave Shields should handle YouTube filtering without triggering the enforcement screen. Any YouTube-specific compatibility recovery should distinguish current visible enforcement UI from stale hidden SPA DOM and should not interfere with normal playlist navigation.

Reporter: **Skeiver** — https://github.com/Skeiver
