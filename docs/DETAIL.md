![Sidebar media player: the capsule bar docked above the input box, with the player panel showing QQ Music / Local Music tabs and a cover grid](preview.svg)

# Sidebar media player · full description

> Version **1.6.50** ｜ Requires DSH core **>=0.2.2-rc.1** (tested on **0.3.0-rc.4**) ｜ Third-party hobby tool, not an official QQ Music product

This plugin puts "listen to music, watch video, watch MVs — all inside the DSH sidebar" into one player, and makes **any audio/video file you click from an artifact link play right there in the sidebar**. Below is every feature, including what is new in this release.

---

## 1. Unified sidebar audio/video viewer

A host-registered player that opens files from the sidebar file tree and pops up automatically when you click an audio/video path chip in an artifact link.

- **Supported formats**
  - Video: `mp4` / `webm` / `mov` / `m4v` / `ogv`
  - Audio: `mp3` / `wav` / `flac` / `ogg` / `opus` / `m4a` / `aac`
- **Click and it plays (new in 1.1.0)**: the plugin registers an audio/video renderer into the official `documentPreviews`, so clicking a **path chip in an artifact link** or a **file in the sidebar file tree** pops up a "Player" tab and starts playing immediately — no download step, no hand-off to a system player. Since 1.6.50 files outside the workspace open too (single-file allowance only; directory browsing stays fenced).
- **A scrubber you can actually drag**: the host exposes a Range(206) streaming route; because the desktop shell strips `content-length` and collapses `seekable` to zero width, the player fetches the whole file as a Blob and hands it to `<video>` / `<audio>`. Duration and seeking therefore work — **the same fix rescues QQ Music MV seeking**.
- **Subtitles**: same-name `.srt` / `.vtt` / `.ass` are auto-loaded (converted to VTT host-side); the subtitle layer has on/off, 4 font sizes and 3 positions, remembered locally.
- **Unsupported codecs** (`wma` / `ape` / `ncm` / `qmc` …) report "not supported" explicitly instead of playing silence.
- **Resume after reload / restart (1.6.42 onward)**: remembers the current queue, track, playback position, MV position, volume and speed. After a reload or restart it returns to the last position paused and only makes sound after you press play. The snapshot lives in one overwritten `localStorage` key, does not grow with listening time, and never stores audio or video files.

---

## 2. QQ Music "watch MV" — the full chain

Started in 1.2.0 and matured across 1.6.x: per-track MV → MV channel → filters → quality → prev/next → capsule takeover.

### 2.1 Watch the MV of one track (1.2.0)

When the current track is an online QQ Music song with an official MV, a **film-icon** button appears in the main control row; clicking it swaps the cover area for the MV video, and clicking again returns to audio **without touching normal audio playback**. The host serves `/qq/mv/<vid>` as a same-origin streaming proxy (Range/206 passthrough) and resolves `vid` through the public `fcg_play_single_song` API, so **no login is required**.

### 2.2 Seekable MV (1.4.0)

The MV is also fetched as a whole-file Blob, so `seekable` is complete and the scrubber can be dragged anywhere.

### 2.3 UI cooperation while an MV plays (1.4.0 / 1.4.1 / 1.5.1)

- The MP3 **scrubber, time row, button row and spectrum** are hidden automatically, leaving only the MV's own controls — no two progress bars fighting.
- The capsule **stops showing lyrics** in MV mode, so two lyric layers never overlap.

### 2.4 Previous / next MV (1.4.0 → 1.6.6)

The MV card header carries prev/next buttons:

- In playlists and in the "MV only" view they use an **independent navigation cursor with three-level index resolution** over the **full play list**, walking track by track to the nearest MV-capable song and **actually switching the current track** (no more "MV changes but the song doesn't").
- Probes carry a **3.5 s timeout** and run in **concurrent batches**, so one stuck probe cannot hang the whole batch.
- When a full lap finds nothing, **the current MV keeps playing** and you only get the hint "no more MVs upwards / downwards".

### 2.5 MV channel tab (1.6.0)

The QQ Music panel gains an "MV" tab mirroring the web MV section: cover grid, search, paging, click a cover to play.

- Inside the channel, prev/next move ±1 through an **in-memory list with zero network round-trips**, so "switch a few times then nothing happens" cannot occur.
- The host adds a `/qq/mv-search` route.

### 2.6 MV channel filters (1.6.1)

Three chip rows: **region** (all / mainland / HK-TW / western / Korea / Japan), **version** (all / MV / live / cover / dance), **sort** (newest / hottest).

### 2.7 MV quality selection (1.6.4)

- A quality button in the MV card header shows the current tier (e.g. `720P`); opening it offers **标清 360P / 高清 480P / 超清 720P / 全高清 1080P**.
- Tier names come **straight from the upstream `filetype`**; tiers the account cannot access are not listed (without login you usually get 360/480/720 only).
- **720P is the default.**
- Switching happens **in place**, keeping the playback position.
- The host now keeps **every tier** returned by `GetMvUrls` (the old code only took the last one), and the MV stream proxy accepts `?q=<tier>`.
- ⚠️ This release touches the host half, so **a full client exit and restart is required**.

### 2.8 MV grid follows the column setting (1.6.5)

The MV grid shares the **same 6–10 column setting** as the song grid (driven by the main control row button), with proportional card font scaling and page size = columns × 3 rows.

### 2.9 MV paging unified with the song list (1.6.7 / 1.6.8)

The pager uses the same compact style as the song list (`prev | 1/20 · 355 MVs | next` on one left-aligned line) and moved **above** the grid, on the same row position as "Play all".

### 2.10 "MV only" funnel toggle (1.3.0 / 1.4.7)

A **funnel-icon toggle in the main control row** — same style and place as the heart/loop/lyrics buttons, highlighted when on, state remembered locally. When on, every song list (search / playlists / charts / new songs / my playlists) keeps **only tracks with an official MV**; each is probed once via `/qq/mv-vid` and cached.

### 2.11 The capsule switches to MV (1.5.0 / 1.5.1 / 1.6.3)

While an MV plays, **the whole capsule enters MV mode**:

- the title reads `MV · song`;
- progress/duration **follow the MV `<video>` in real time**;
- play/pause **drives the video** (pause only pauses — it no longer closes the MV);
- prev/next jump between songs that actually have an MV;
- the stop button **exits MV mode back to music** and clears the channel state so the next entry cannot mix up.

Closing the MV instantly restores normal audio behaviour; **audio playback logic is untouched**.

### 2.12 No double audio on start (1.6.1)

Starting an MV pauses the audio first, so video and song never sound at once.

---

## 3. Theme and visual consistency (1.6.9 – 1.6.27)

This round collapsed dozens of button looks into one system that stays clean in both themes.

- **Only two button skins in the whole panel**: soft fill when unselected, brand green with a white label when selected / primary. Category chips and ghost buttons use the same soft fill, with no white outline boxes (1.6.14 – 1.6.16).
- **The brand colour is hard-coded to `#2f9e6e`** instead of the host's `--dsw-alias-brand-primary`, which is near-white in dark theme and near-black in light theme and used to turn buttons black in light mode (fixed in 1.6.20).
- **Light-theme legibility (1.6.17 – 1.6.21)**: every button, search input and tab uses a **fixed neutral grey** `rgba(128,128,128,·)` for fill and border — it adapts to both themes and never drifts with a token; focus turns the border brand green.
- **Unified sizing**: buttons use `padding 5px 12px` / `border-radius 8px` / `font-size 13px` / `line-height 1.2` (28 px tall); tab-row icon buttons use the `.smp-pp-tab.icon` variant so they match text tabs in height (1.6.24).
- **The capsule uses neutral greys only (1.6.22 / 1.6.23)**: right-hand icon buttons, the favourite heart, note glyph, volume speaker, playlist button and progress fill all moved from colour to neutral grey, signalling state by brightness and fill; **brand green stays inside the panel**.
- **Layout details**: tabs plus hide-list / refresh / check-update merge into the control row and right-align, saving a whole row (1.6.12); the MV channel gets its own content padding so the search box and its button are no longer clipped (1.6.25); MV channel blocks share a 10 px vertical rhythm (1.6.27); the disclaimer block widens to `min(720px,100%)` and uses theme label colours (1.6.26).
- **Dual-instance arbitration (1.6.2)**: after a ⚡hot reload the host still caches the old bundle, so two client instances mounted and raced for the same slots, making the capsule disappear; the newest instance now wins and the stale one stands down.

---

## 4. Player panel (two tabs: QQ音乐 / 本地音乐)

- **Top player area**: turntable + title, lyrics (two-line or lyric board), live spectrum (full bars), pitch readout (Hz + note name + cents ruler), scrubber, control row.
- **Tab row**: `QQ音乐` / `本地音乐` tabs (clicking a tab auto-expands the list) + `Hide list` (keeps only the top player) + `⟲` refresh QQ data (no page reload, no playback interruption) + `⟳` check for updates.
- **Control row**: candidate buttons share one visual style; how many appear depends on the current mode and available features (the subtitle button only appears for video with a subtitle file detected; the lyrics on/off and lyric-mode buttons only for audio; the row wraps on narrow widths without clipping) —
  favourite, previous, play/pause, next, stop, volume, playback rate 0.5–2, loop (order → single → shuffle), spectrum on/off, capsule spectrum (full / thin bars), subtitles, lyrics on/off, lyric mode (two-line / board), lyric effect (none / slide / blur / karaoke / rainbow), capsule position (top / bottom / hidden), grid columns (6–10), compact bar.
- The former standalone "settings" tab has been folded into this control row; the "download original file" button was removed in 0.2.23.

---

## 5. Local music library

- Recursively scans the music directory (depth fixed at 8 levels, not configurable in the UI), with rescan, pick-directory and per-row play; the list shows at most 20,000 entries.
- Audio items are read as a **whole-file Blob** so duration and seeking are complete and reliable; **video** and files over 250MB still stream from `/media` to keep memory flat.
- Playlists/items without artwork fall back to a **vinyl record icon** (also shown inline in each list row).

---

## 6. QQ Music online library

- Search, charts, playlists (including "I like"), new songs; 1:1 `contain` artwork, VIP corner badge, small play button.
- **Favourites are shared with QQ Music's own "I like"**: capsule heart, panel heart and card heart all read and write the same remote collection (host `GET /qq/liked` / `POST /qq/fav`), not a local flag. A liked heart turns **red**; a failed write shows a red hint on the bar and rolls the icon back; an expired login flips the panel to "not signed in" with the QR entry.
- **An empty queue plays "I like" first**: with no playlist loaded, pressing play on the capsule opens the panel and starts the first track of "I like".
- Lyrics (with word-by-word fallback), MV proxied same-origin with Range/206 passthrough.
- Grid columns adjustable 6–10; the pager sits on the same line as "Play all" so the list never loses a row to the footer.
- **VIP / green-diamond switches (new in 1.0.6, VIP skip on by default)**: on a non-VIP account, tapping a VIP track makes the host return 404 and the bar reports "cannot get playback URL", so a playlist full of VIP tracks is effectively unplayable. Two monochrome switches therefore sit at the end of the player's main control row, and **VIP skip starts enabled**:
  - **"VIP" switch** (on by default): track clicks, "Play all", previous/next and end-of-track auto-advance (sequential and shuffle) **all skip VIP tracks** and land on the next playable one; when the whole queue is VIP you get an explicit message instead of a silent stall. State lives in `prefs.skipVip`.
  - **"绿钻" switch** (off by default): turn it on to skip green-diamond tracks entirely as well ("only completely free tracks"), and it **automatically turns the "VIP" switch on too** (turning green-diamond off only disables itself). State lives in `prefs.greenOnly`.
  - Both live in the **player main control row** (the volume / speed / loop row), at the tail of the icon group, green-diamond first then VIP; the enabled state is filled, the disabled state is dimmed, and only theme semantic colours are used, so dark and light themes both look clean.

---

## 7. Capsule bar

- **Three positions**: above the input box (default) / bottom of the window / hidden. Choosing "hidden" stops rendering the capsule entirely (the panel's top player is unaffected).
- **What it shows**: artwork + title + artist + lyrics (two lines) + spectrum (full / thin bars) + progress bar + a row of icon buttons (favourite, previous, play/pause, next, stop, volume, playlist).
- **Full takeover in MV mode** (see 2.11): the title carries the `MV ·` prefix, progress follows the video, and the buttons drive the video.
- **Neutral greys only** (1.6.22 / 1.6.23), keeping a clear division of labour with the panel's brand green.

---

## 8. How changes take effect

| What changed | How it takes effect |
| --- | --- |
| `lib/client.js` (client bundle) | skill-browser **⚡ hot reload** (or a `Ctrl+Shift+R` hard refresh) |
| `lib/index.js` (host half) / `package.json` / `cordis.patch.yml` | **fully exit the DSH client and start it again** (the host is a Node process with no hot reload) |

> To verify: the host logs `host half mounted (vX.Y.Z)` at startup; the client writes `apply-enter vX.Y.Z` to the diag log.

---

## 9. Known limitations

- Only the containers/codecs listed above are supported; `wma` / `ape` / `ncm` / `qmc` report "not supported".
- MV quality is limited by account entitlement: without login you usually get 360P / 480P / 720P; 1080P and above require membership.
- QQ Music endpoints are public web endpoints; once the login session expires you need to scan the QR code again.
- Local library scan depth is fixed at 8 levels and not exposed in the UI.
- This is a third-party hobby tool with no affiliation to Tencent / QQ Music; copyright belongs to Tencent / QQ Music and the repository is taken down on a rights-holder request.

---

## 10. Credits & provenance

The upstream reference baseline is `dsh-music-player v1.0.4` (MIT, by kendu76; tag commit `89b4e2b`, 2026-11-09). The first version drew on its capsule-bar placement, two-layer container structure and part of its shell sizing and styling values; the relevant source sections retain the upstream copyright and MIT permission notice. **The current 1.6.x interface and interactions have since been substantially reworked in this project** (unified 28px controls with two button skins, hard-coded brand green #2f9e6e and fixed neutral greys, single-style control-row buttons and menus, the three-position capsule and compact bar, whole-capsule takeover while an MV plays, quality / volume / speed / loop controls, lyric / spectrum / pitch / subtitle areas and the list grid). It differs substantially from upstream v1.0.4 and is no longer the upstream interface. The QQ Music API layer in `lib/qq.js` and `lib/qrc.js` retains the upstream v1.0.4 MIT implementation, with copyright remaining with the original author, kendu76. The sidebar move, the button system, the later UI rework and the main features are original to this project. See the "Credits & provenance" section of the README.
