# Chromium validation report — playlist-safe v6

## Result

**21 / 21 tests passed** in the Chromium 144 DevTools/CDP simulation harness used to validate the v6 runtime logic.

## Important scope note

Direct live YouTube access from the automated test environment was administratively blocked. Therefore, the harness result validates the scriptlet logic, event ordering, request scoping, recovery safeguards, and simulated YouTube player/SPA behavior. It is not presented as a substitute for live YouTube validation.

The decisive live validation was performed in the reporter's real Brave browser. The reporter confirmed that the final v6 works for both normal videos and playlists.

## Covered regression cases

The harness included checks for the following behaviors:

1. Scriptlet initializes only once through its global guard.
2. Diagnostics object is created and marks the scriptlet as loaded.
3. Network-machine experiment flags are patched when YouTube config is available.
4. Fetch wrapper is installed without changing non-player request behavior.
5. XHR wrapper is installed without changing non-player request behavior.
6. `/youtubei/v1/player` is recognized as a targeted player endpoint.
7. `/player` is recognized as a targeted player endpoint.
8. Non-YouTube absolute player-like URLs are not treated as valid targeted YouTube endpoints.
9. Player request bodies remain unchanged when no recovery marker is active.
10. `lactmilli` recovery applies `params=8AUB` and `lactMilliseconds`.
11. `channel` recovery applies `clientScreen=CHANNEL` for the WEB client.
12. Referer values receive the isolated `#reloadxhr` marker in recovery requests.
13. Normal single-video startup does not cause false recovery.
14. A stale hidden anti-adblock renderer is ignored.
15. A visible anti-adblock renderer is detected.
16. Recovery is suppressed during `yt-navigate-start`.
17. New-video state is reset after SPA navigation.
18. The 1600 ms post-navigation grace period prevents premature playlist recovery.
19. Playlist video changes do not trigger a false `loadVideoById()` recovery from stale hidden enforcement DOM.
20. If media is actively playing while visible enforcement UI remains, only the visible enforcement/error node is hidden instead of reloading the player.
21. A genuinely blocked/inactive player can enter the narrow, cooldown-limited recovery path.

## Playlist regression addressed

The earlier workaround could see an anti-adblock/error renderer still present in YouTube's SPA DOM after a video change and interpret that stale hidden node as an active failure. That could trigger recovery while the next playlist item was still initializing.

v6 prevents this by combining actual-visibility checks, `yt-navigate-start` suppression, per-video reset, and a 1600 ms post-navigation stabilization period.

## Live validation outcome

Reporter confirmation in Brave:

- normal video playback works;
- anti-adblock state is recovered in the tested setup;
- playlists work;
- same-tab playlist transitions no longer exhibit the v5 false-recovery regression.

## Environment distinction

A previously captured Brave environment before the final update was:

- Windows 11 24H2, build 26100.9168
- Brave 1.93.129
- Chromium 151.0.7922.71
- 64-bit

The exact final Brave build after the later update was not re-captured, so this document does not claim that the previously captured version is the final current version.
