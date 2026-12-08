# My Changes

This document describes the commits on the `fork` branch that sit on top of upstream FreeTube `development`, in the order they were committed (oldest first).

## Table of Contents

1. [Trigger auto-fetch when switching profiles](#trigger-auto-fetch-when-switching-profiles)
2. [Add setting for Profile Select Dropdown Columns](#add-setting-for-profile-select-dropdown-columns)
3. [Add mousewheel playback rate over More Settings button and fix interval](#add-mousewheel-playback-rate-over-more-settings-button-and-fix-interval)
4. [Add playlist membership indicators to thumbnails and watch page](#add-playlist-membership-indicators-to-thumbnails-and-watch-page)
5. [Swap watch page layout button - next recommendations and video metadata](#swap-watch-page-layout-button---next-recommendations-and-video-metadata)
6. [Auto-load comments when video player is ready](#auto-load-comments-when-video-player-is-ready)
7. [feat: add WatchSync client to sync user data across devices](#feat-add-watchsync-client-to-sync-user-data-across-devices)
8. [Add MY-CHANGES.md documenting fork commits](#add-my-changesmd-documenting-fork-commits)
9. [feat: authenticated local playback via imported Firefox cookies](#feat-authenticated-local-playback-via-imported-firefox-cookies)
10. [feat: subscribe to playlists like a channel](#feat-subscribe-to-playlists-like-a-channel)
11. [feat: add proxy toggle button to watch page toolbar](#feat-add-proxy-toggle-button-to-watch-page-toolbar)
12. [feat: add video transcript section to watch page](#feat-add-video-transcript-section-to-watch-page)
13. [SABR: a pending PO token is replaced in the live session, not by a reload](#sabr-a-pending-po-token-is-replaced-in-the-live-session-not-by-a-reload)
14. [fix: one SABR backoff no longer triggers a player reload](#fix-one-sabr-backoff-no-longer-triggers-a-player-reload)
15. [feat: proxy button cycles Off, ts-exit and NymVPN, right-click changes server](#feat-proxy-button-cycles-off-ts-exit-and-nymvpn-right-click-changes-server)
16. [fix: playback stopping early on VPNs](#fix-playback-stopping-early-on-vpns)

---

## Trigger auto-fetch when switching profiles

Makes the Subscriptions feeds refresh automatically when the active profile changes, instead of waiting for a manual reload. The four subscription tab components (`SubscriptionsLive`, `SubscriptionsPosts`, `SubscriptionsShorts`, `SubscriptionsVideos`) and the `utils` Vuex store module are updated so that switching profiles kicks off a fresh fetch for the newly selected profile's channels.

## Add setting for Profile Select Dropdown Columns

Adds a user-configurable setting controlling how many columns the profile selector dropdown (`FtProfileSelector`) lays its profiles out in. A new control is added to the Profile Settings view, the value is persisted through the `settings` store module, and the dropdown CSS uses it to render the grid. New `en-US` / `en-GB` locale strings are added for the setting label.

## Add mousewheel playback rate over More Settings button and fix interval

Two related tweaks to the Shaka video player's playback-rate handling:

- Scrolling the mousewheel while hovering over the overflow menu ("More Settings") button now adjusts the playback rate, without needing to hold Ctrl/Cmd.
- Fixes the existing mousewheel playback-rate handler to step by the configured `videoPlaybackRateInterval` instead of a hardcoded `0.05` increment, so it matches the keyboard-shortcut behaviour.

## Add playlist membership indicators to thumbnails and watch page

Surfaces playlist membership directly on video thumbnails and the watch page:

- Shows a green bookmark icon on a thumbnail when the video belongs to any user playlist other than the quick-bookmark ("Favorites") playlist. Clicking it removes the video from that playlist.
- Changes the quick-bookmark button icons from bookmark/check to an outline/solid heart.
- Ports the same heart icon and named-playlist bookmark indicator to the watch page action buttons.

Touches `ft-list-video` (thumbnail list item), `WatchVideoInfo`, the `_ft-list-item` styles, registers the needed icons in `main.js`, and adds locale strings.

## Swap watch page layout button - next recommendations and video metadata

Adds an alternative watch-page layout, gated behind a new opt-in toggle:

- Video info (title, channel, subscribe) moves to its own grid area below the video. Chapters, Description, and Comments move into the right sidebar column, and the "Up Next" recommendations move below the video info.
- The layout is controlled by a new "Swap positions of next recommendations and video metadata sections" toggle in Player settings (off by default, so the original layout is preserved).
- A button in the watch page action buttons row toggles the same setting for quick access.

Changes span Player settings, `WatchVideoInfo`, the `Watch` view (JS, SCSS, template), the `settings` store module, and `en-US` locale strings.

## Auto-load comments when video player is ready

Loads the comment section automatically once the player is ready, instead of requiring the user to click "Click to View Comments". `CommentSection` now watches the `videoPlayerReady` prop and calls `getCommentData()` when it becomes true.

## feat: add WatchSync client to sync user data across devices

Adds **WatchSync**, a feature that keeps multiple FreeTube installs in sync by pushing user data to a self-hosted central store and pulling back the merged result. Subscriptions, playlists, watch history, and search history are synced; app settings are opt-in. The matching server and its web app live in a separate WatchSync repo.

### What gets synced and how merges work

- A new `watchSync` Vuex module gathers all local datastore records (subscriptions/profiles, playlists, history, and search history), POSTs them to the server, and applies the merged response back.
- Merges use **union semantics**, so a sync never deletes local data: - History and search history are overwritten with the (superset) merged set on a full snapshot. - Playlists and profiles are **upserted** and then re-grabbed so the UI reflects the merged state.
- App settings are only included when the include-settings toggle is on.

### Device identity

- New WatchSync settings are persisted via `settings.js`: enabled, url, token, interval, include-settings, log, and a server-assigned `clientId`.
- On each sync the client sends its stored `clientId` and persists the id the server assigns/echoes, so the server recognises this specific device across syncs.

### Auto-sync scheduler

- A scheduler started on app mount drives the periodic auto-sync. It's a no-op unless WatchSync is enabled.
- On launch it kicks an immediate sync so opening the app picks up changes made on other devices, then repeats on the configured interval.
- The module keeps a bounded log of past syncs for display in the UI.

### Incremental pull with a version cursor

The **download** is incremental, so a device no longer fetches the entire store on every sync. The server stamps every record with a version (`seq`) and accepts a `?since=N` cursor, returning only records changed since N.

- A persisted `watchSyncLastVersion` cursor tracks the highest store version this device has applied (`0` = full snapshot). It's **device-local**, so it's added to `NON_SYNCED_SETTING_IDS` and never synced as a setting itself.
- `performWatchSync` sends `?since=<cursor>` when the cursor is greater than 0, and after applying the response advances the cursor to the server's version.
- If the server is behind the cursor (e.g. it was restored from a backup), the cursor resets to 0 so the next sync re-bootstraps with a full snapshot.
- The cursor also resets to 0 when the server URL changes, since versions are not comparable across servers.
- `applyWatchSyncResult` gains an `incremental` flag: a delta is applied by **upserting** history/search history (so unchanged local records aren't wiped), while a full snapshot keeps the fast bulk overwrite. Playlists, profiles, and settings were already upserted in both paths.
- Pushes are unchanged — the client still sends all local records each sync. Only the **download** is incremental.

### UI

- A new WatchSync view and `/watchsync` route: sync URL/token inputs, a sync-frequency number box (default 15 min), auto-sync and include-settings toggles, Save and manual "Sync now" buttons, this device's assigned sync ID, a last-sync summary, and a per-sync log.
- A new sidebar button between Settings and About, `en-US` strings, and the FontAwesome icons it needs (rotate, circle-check, circle-question).

## Add MY-CHANGES.md documenting fork commits

Adds this `MY-CHANGES.md` document itself. It records every commit on the `fork` branch that sits on top of upstream FreeTube `development`, with a table of contents and one section per commit explaining what that commit does. The file is meant to be a human-readable overview of the fork's divergence from upstream, kept in sync as commits are added, squashed, or amended.

## feat: authenticated local playback via imported Firefox cookies

Lets FreeTube's **built-in** player play videos that normally require being signed in — age-restricted, members-only, region-locked, and "sign in to confirm you're not a bot" — by making the local (Innertube/youtube.js) extraction optionally authenticated with the user's real YouTube cookies, imported automatically from a Firefox profile. This mirrors what `yt-dlp --cookies-from-browser firefox:<profile>` does for the external mpv player, but keeps playback inside FreeTube. It is opt-in, Firefox-only, and scoped to video playback so all other requests stay anonymous.

### How it works

- **Reading the cookies (main process):** a new `src/main/browserCookies.js` parses Firefox's `profiles.ini`, copies the chosen profile's `cookies.sqlite` to a temp file (Firefox keeps it locked while running), and reads the YouTube/Google cookies with the built-in `node:sqlite` module — Firefox stores cookies unencrypted, so there is **no native dependency** and no OS-keyring decryption (unlike Chromium browsers).
- **Getting the cookies sent:** Electron's renderer `fetch` silently drops a manually-set `Cookie` header, so the imported cookies are injected into the default session's cookie jar (reusing the same `session.defaultSession.cookies.set` approach FreeTube already uses for CONSENT/SOCS); Electron then attaches them automatically. The cookie string is also passed to `Innertube.create({ cookie })` so youtube.js can derive the `Authorization: SAPISIDHASH` header.
- **Wiring:** `createInnertube` gains a `cookie` option; `getLocalVideoInfo` takes the cookie and uses it for both the player request and the `WEB_EMBEDDED` age-gate fallback. The `Watch` view resolves the cookie (when enabled) and passes it down; the cookie string is cached in renderer memory for the session and **never written to the settings database**. The existing poToken flow is untouched.
- **IPC:** three new channels — `LIST_FIREFOX_PROFILES`, `GET_BROWSER_COOKIES` (reads + injects, returns a summary), and `CLEAR_BROWSER_COOKIES` (removes exactly the injected cookies, leaving FreeTube's own intact).

### UI

- An **Enable cookies** toggle (a cookie-bite icon) sits in the watch-page action buttons row, just left of the "Swap watch page sections" button, in `WatchVideoInfo`. It turns red (`primary` theme) when authenticated playback is on and grey when off, toasts the result, and imports/clears the cookies on toggle. (Electron only.)
- A new **Account Cookies** settings section (`AccountCookiesSettings.vue`, registered in `Settings.vue`) selects the browser (Firefox) and profile (defaults to the default profile) and has a "Refresh cookies" button.

### Uploading the cookie for Android via WatchSync

The FreeTubeAndroid fork has no local browser to import cookies from, so when account cookies are enabled here, every WatchSync push appends a `settings` record `{ _id: 'accountCookieString', value: <cookie string> }` — sent even when settings sync is off, and imported fresh from the browser each sync. The id is in `NON_SYNCED_SETTING_IDS`, so no device's _persisted_ copy is ever gathered or applied through the generic settings round trip; only the desktop's fresh in-memory value flows (this stops a stale copy on another device from winning the server's last-push-wins settings merge). The Android fork picks the record out of the sync response, persists it, and injects it into its WebView cookie jar at playback time — see the matching commit in FreeTubeAndroid.

### Notes / risks

- Authenticating a third-party client with real account cookies carries a non-zero account-ban risk (the same risk the mpv/yt-dlp setup already has) and ties those playback requests to the Google identity.
- Cookies expire/rotate, so they're re-imported once per app session and via the manual refresh button.

Adds settings keys `useAccountCookies`, `accountCookiesBrowser`, and `accountCookiesProfile`, plus `en-US` locale strings. Touches `src/main/browserCookies.js` (new), `src/constants.js`, `src/main/index.js`, `src/preload/interface.js`, `src/renderer/helpers/api/local.js`, `src/renderer/views/Watch/Watch.js`, `src/renderer/store/modules/settings.js`, `src/renderer/store/modules/watch-sync.js` (the WatchSync upload), `src/renderer/components/AccountCookiesSettings.vue` (new), `src/renderer/views/Settings/Settings.vue`, `src/renderer/components/WatchVideoInfo/WatchVideoInfo.{vue,css}`, and the `faCookieBite` icon registration in `src/renderer/main.js`.

## feat: subscribe to playlists like a channel

Lets profiles subscribe to **YouTube playlists** as if they were channels: videos from a subscribed playlist show up in the Subscriptions feeds alongside channel uploads.

- A new `FtSubscribeListButton` component (with the same per-profile dropdown behaviour as `FtSubscribeButton`) is shown on the playlist page in `PlaylistInfo`, so a remote playlist can be added to or removed from each profile's subscriptions.
- Playlist subscriptions are stored per profile in the `profiles` store via new datastore handlers (`addPlaylistToProfiles` / `removePlaylistFromProfiles`), and fetched through YouTube's playlist RSS feeds: a new `parseYouTubePlaylistRSSFeed` sits next to the channel parser (renamed `parseYouTubeChannelRSSFeed`) in `helpers/subscriptions.js`, keyed by playlist ID instead of channel ID.
- A parallel `subscriptionPlaylistCache` datastore caches fetched playlist videos like the channel subscription cache, with matching sync events (`SUBSCRIPTION_PLAYLIST_CACHE`) plumbed through the main process and preload so the cache stays consistent across windows.
- The subscription feed views (`SubscriptionsVideos`, `SubscriptionsLive`, `SubscriptionsShorts`) and `SideNav` treat subscribed playlists like channels when refreshing and listing subscriptions.

## feat: add proxy toggle button to watch page toolbar

Adds an `FtIconButton` to the watch page action-buttons row, immediately left of the account cookies button, that toggles the configured proxy on and off without opening Settings.

- Uses the `network-wired` icon (the same one the Proxy Settings protocol dropdown uses), shows `primary` (red) when enabled and a greyed-out `secondary` when off — the same colour pattern as the cookies toggle — and only renders in Electron builds.
- `toggleProxy()` calls `window.ftElectron.enableProxy(url)` / `disableProxy()` and dispatches `updateUseProxy`, i.e. the same code path as the Proxy Settings toggle, so the two stay in sync either way. Toggling closes existing connections (`session.setProxy` + `closeAllConnections` in the main process), so flipping it mid-playback briefly re-buffers.
- Tooltip strings `Proxy: on` / `Proxy: off` are added under `Settings.Proxy Settings` in `en-US.yaml`.

Touches `src/renderer/components/WatchVideoInfo/WatchVideoInfo.{vue,css}` and `static/locales/en-US.yaml`.

## feat: add video transcript section to watch page

Shows a collapsible Transcript card between chapters and description on videos with captions. Fetches segments via the video's timedtext caption tracks (the `/get_transcript` endpoint is currently blocked by YouTube bot detection, see LuanRT/YouTube.js#1102). Clicking a segment seeks the player; a language dropdown appears when multiple tracks exist and a download button exports the transcript as a `.txt` file. The currently spoken segment is highlighted and auto-scrolled into view as the video plays, pausing briefly when the user scrolls manually. Local API only — Invidious does not expose transcripts.

New `WatchVideoTranscript` component; touches `helpers/api/local.js`, the `Watch` view, and `en-US.yaml`.

## SABR: a pending PO token is replaced in the live session, not by a reload

Cherry-picked from the `ShiroiKuma0/shiroikuma-jiyudoga` fork. Fixes the stall at ~0:59-1:01 on SABR playback (upstream FreeTube issue #10024): when googlevideo grades the proof-of-origin token as "pending" (STREAM_PROTECTION_STATUS 2), it serves only the first minute of media and then nothing but control parts, so the old retry-loop guard ended up rebuilding the whole player, sometimes several times per video.

- On the first status 2 or 3 answer, `SabrSchemePlugin` mints a fresh content-bound token via the new `refreshPoToken` callback on `sabrData` — `generateFreshContentPoToken` in `local.js` re-fetches the watch page for a fresh challenge and calls `window.ftElectron.generatePoToken` (Electron only) — then swaps the token into the running stream state and bumps its generation so retries carry the new token. Up to three refreshes per session, one in flight at a time, and acceptance is logged.
- Every player reload now names its cause (`sabr:server`, `sabr:backoff-loop`, `sabr:retry-loop`) in the log and in the toast, plus session age, request count, host, protection status and per-cause details, so a reload can be told apart on devices where the log is out of reach. `onPlayerReloadRequested` in `Watch.js` takes the cause and formats the toast.
- Adapted during the cherry-pick: the source repo's earlier commits carried a refused-response logger and an Android hardware decoder-stall recovery feature, which were left out (their supporting state and hooks don't exist here); the Android `generatePOToken` branch was dropped since this fork is Electron only.

Touches `src/renderer/components/ft-shaka-video-player/ft-shaka-video-player.js`, `src/renderer/helpers/api/local.js`, `src/renderer/helpers/player/SabrSchemePlugin.js`, and `src/renderer/views/Watch/Watch.{js,vue}`.

## fix: one SABR backoff no longer triggers a player reload

The backoff-loop guard in `SabrSchemePlugin` added the backoff it had just waited out to `cumulativeBackOffTimeMs` and then added it again when comparing against the 30 s request timeout. A single 16 s backoff from YouTube (16 + 16 = 32 s) therefore rebuilt the player right after the wait instead of sending the retry, and the new session got the same 16 s backoff, looping indefinitely (logged as `SABR player reload (backoff-loop)` at session age ~16 s with one backoff). The guard now counts each backoff once. Upstream has the same bug.

Touches `src/renderer/helpers/player/SabrSchemePlugin.js`.

## feat: proxy button cycles Off, ts-exit and NymVPN, right-click changes server

Each press of the watch page proxy button moves to the next state: Off (grey), ts-exit (red, port 8888), NymVPN (green, port 8889). Both proxies run on ts-exit and are deployed by the self-hosted `Egress-proxy` repo.

- The state is derived from the existing `useProxy` and `proxyPort` settings, so there is no new setting: it survives restarts, and Proxy Settings and the PO token generator follow it. The protocol and host still come from Proxy Settings; only the port is switched, via constants in `WatchVideoInfo.vue`.
- The tooltip names the current state. `Proxy: on` is replaced by `Proxy: ts-exit` and `Proxy: NymVPN` in `en-US.yaml`.
- YouTube blocks some Nym servers (403 errors), so right-clicking the button while it is on NymVPN changes server. It runs `nym-vpnc reconnect` on ts-exit over SSH and waits for the tunnel to come back (up to about 30 s). Meanwhile the button turns amber with a spinning icon, and toasts mark the start and result. Right-click does nothing in the other states.
- The SSH target and command are fixed in the main process, via a new `RECONNECT_NYM` IPC channel, and it needs passwordless SSH to `ubuntu@100.64.0.5`.

Touches `src/constants.js`, `src/main/index.js`, `src/preload/interface.js`, `src/renderer/components/WatchVideoInfo/WatchVideoInfo.{vue,css}` and `static/locales/en-US.yaml`.

## fix: playback stopping early on VPNs

YouTube answered 403 for most videos on VPN IP addresses, and stopped the rest after 60 s by rejecting their PO token.

- **Direct streams:** normal videos now get their streaming URLs from the VISIONOS client (`useDirectStreams` in `local.js`), which needs no PO token and has no preroll ads to wait for. Live streams, made for kids videos and videos played with account cookies still use SABR.
- **SABR fallback:** the player response embedded in the watch page is no longer used, as its URLs answer 403 (upstream PR FreeTubeApp/FreeTube#10230). The "Electron" part is no longer stripped from the user agent, as that made about half of all PO tokens invalid (upstream PR FreeTubeApp/FreeTube#10192).
- **IPv4 only for www.youtube.com:** YouTube blocks the IPv6 address of the Mullvad server but not its IPv4 address. Chromium can't turn IPv6 off, so `host-resolver-rules` maps the host to `ipv4.google.com`.
- **Proxy button:** switching route reloads the video at the same position, because the streaming URLs are tied to the IP address. Turning the proxy off now also turns it off for the PO token generator.

Touches `src/main/index.js`, `src/main/poTokenGenerator.js`, `src/preload/interface.js`, `src/renderer/helpers/api/local.js`, `src/renderer/views/Watch/Watch.js`, `src/renderer/components/WatchVideoInfo/WatchVideoInfo.vue` and `static/locales/en-US.yaml`.

---

## Local build notes (not a commit)

- `_scripts/build-appimage.mjs` is a git-excluded helper that builds only the x64 AppImage target (output: `build/FreeTube-<version>.AppImage`). Use it instead of `pnpm run build-release`, which builds deb/zip/7z/rpm/AppImage/pacman all at once.
- Full local AppImage build: `pnpm run pack && node _scripts/build-appimage.mjs`, then copy to `~/AppImages/FreeTube-fork.AppImage` and `chmod +x`.
