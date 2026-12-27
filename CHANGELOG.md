# Changelog

## v2.1.1 — Lock Screen Widgets, Highlights Fix, Onboarding & Matchday Polish

- **Windows 11 Widgets & Lock Screen:** Fixed black text contrast across all 3 Small Lock Screen widgets (**Live Scores & Matches**, **My Teams**, and **FPL Live Companion**) while preserving `Win+W` Dark and Light themes; added a safe, non-admin **Refresh Widgets Board** button and `v2.0.0 → v2.1.x` upgrade helper note in Settings → Integrations.
- **Highlights Player (MSIX & YouTube Embeds):** Fixed `Playback could not be loaded (Unknown)` in packaged MSIX builds by resolving physical `LocalCacheFolder` WebView2 paths, serving `https://footballbar.app/player.html` in-memory with `Referrer-Policy: strict-origin-when-cross-origin` and `Cache-Control: no-store`, appending `widget_referrer`, and hardening YouTube error diagnostics (`Error 153`/`150`/`101`) and in-app watch fallback.
- **Welcome Setup & Canonical Presets:** Expanded onboarding to 5 steps with an optional, skippable **Connect Your FPL Squad** step before Discover FootballBar; fixed Step 1 Top Competitions & Popular Clubs presets to use real canonical IDs and live crests (eliminating cross-provider legacy ID/logo hijacks and self-healing stale `v2.1.0` crests); isolated onboarding Step 1 search state from `MainPage` and added circular player portraits with graceful initials fallback.
- **Live Table Pill, Ticker & Floating Island Polish:** Fixed live table impact pill math to report live points relative to pre-kickoff standings (`+0 pts`, `+1 pt`, `+3 pts`) with semantic rank-change colors; upgraded the Taskbar Hover Peek Card with club crests, centered dark score pill, clean scorers split, Fluent pin icons, and emerald live dots; polished the Floating Island with match-phase subtitles, single-match quick-action icons, and balanced chevron padding; unified red own-goal (`OG`) ball icons across Match Center header, timeline, and Mini Match Center.
- **Workflow & Fresh-Install Defaults:** Turned Match Center → Mini Match Center into a clean 1-to-1 same-monitor handoff; moved **Agenda** out of the primary navigation tabs into **Settings → Matchday & Anti-Spoiler** with clear `.ics` calendar export guidance; updated fresh-install defaults to **Both Taskbar & FootballBar Island** and **Run at Startup = On** while preserving existing upgraders' saved settings.

## v2.1.0 — Windows 11 Widgets, FPL Live Companion, Provisional Brackets & Tactical Lab

- **Windows 11 Widgets Board & Lock Screen (MSIX Required):** Native `IWidgetProvider` integration with three customizable Adaptive Cards v1.5 widgets — **Live Scores & Matches**, **My Teams**, and **FPL Live Companion** — across `small`, `medium`, and `large` sizes, Lock Screen pinning for Small cards, chronological multi-club schedules, standalone headless COM server refresh with 45-second idle auto-exit, graceful Windows 10 / unpackaged gating, `footballbar://` protocol deep links, and dedicated Settings → Integrations controls.
- **FPL Live Companion:** Inline `FPL` tab featuring My Team live scoring with projected bonus and auto-sub preview (`Post Auto-Subs | Raw XI`), Mini-League Rival Spy & Cheat Sheet, ephemeral What-If Simulator, Planner & Intel (`DEFCON` leaders, GW Dream Team, 5-GW FDR ticker, Set-Piece Hub), and context-aware Player Profile → FPL navigation.
- **Dual-Mode & Provisional Knockout Brackets:** Always-visible Bracket tab across all competitions with interactive `Full Tree` + `Detailed` views, ordered domestic cup rounds, and live provisional League Phase projections (`A / B` dual-crest ties) for UEFA Champions League, Europa League, and Conference League before the official draw locks in.
- **Team Hub & Player Profile Upgrades:** Official telemetry Fixture Difficulty ratings, framed header Next Match spotlight, clickable Recent Form strip, Last Starting XI `Last Match | Season` stat toggle, Yellow & Red Card discipline leaders, single-player 6-axis Player Traits Radar Hexagon, Player Recent Form match log, contract/loan info, and competition logos across trophies and active tournaments.
- **Match Center Tactical Pitch Visuals, Versus Lab & Season Wrapped:** Unified Shot Map, Touch Heatmap, and Cumulative xG Flow with Shot Map / xG Pro share cards; global Player vs. Player and Club vs. Club Versus Comparison Lab; Matches Watched Diary and Season Wrapped with shareable PNG export.
- **Settings Reorganization, Onboarding & Integrations:** Two-column categorized Settings shell with instant cross-category search, 4-step fresh-install Onboarding with Features & Integrations Showcase, confirmed Reset to Fresh Install flow, 6×1 accent grid, club crest/portrait favorites with priority reordering, plus opt-in Discord Activity Status, localhost OBS Browser Source / Stream Deck API, Discord/Telegram Webhooks, and Windows Dynamic Lighting goal sync.
- **Search, Matchday Polish & Reliability:** Global `Ctrl+K` Search Overhaul, Telstar vector football icon, deepened Matchday Wall with competition `"+ Wall"`, Matchday Overlap prompt, borderless CompactOverlay PiP Mini Match Center with live kickoff countdown, warm & cold `footballbar://` activation routing, `v2.0.0 → v2.1.0` Microsoft Store fleet recovery, and hardened reliability verified across 1,019 passing tests.

## v2.0.0 — Appearance Studio, Matchday Wall & Precision Audio

- **Appearance Studio:** Pure OLED Black (`#000000`), Windows 11 Mica & Frosted Acrylic glass surfaces (with automatic Windows 10 fallbacks), Dynamic Club Accent with WCAG contrast clamping and followed-club priority reordering, Windows Auto Accent (`UISettings` wallpaper/system sync), curated football accent presets, full dynamic accent propagation across UI chrome and controls with fixed semantic Home/Away match colors, universal golden favorite stars, and 1:1 Midnight Dark parity.
- **Matchday Wall (`2×2` / `3×2` Pop-Out Mini-Grid):** Always-on-top live score grid featuring a permanent followed/pinned Base Tier vs. `Auto-Fill Live` unfollowed live slot filler, automatic `2×2` → `3×2` expansion on 5+ eligible matches, drag-and-drop tile reordering, full wall awareness in `Add / Manage` with club crests and player tags, one-click `Clear Wall`, and entry points from the Matches toolbar, system tray, and Command Palette (`Ctrl+K`).
- **Upgraded Audio Engine & Custom Goal Horns:** Volume-aware `MediaPlayer` audio engine (`0%–100%` live slider), selectable Sound Packs (`Stadium`, `Classic`, `Broadcast`, `Windows Default`) with instant previews, per-entity `SoundOverride` precedence (`Player > Team > Competition > Global`), and custom `.mp3`/`.wav`/`.m4a` goal horn uploads for followed teams and players.
- **Pre-Match Confirmed Lineup Alerts:** Automatic confirmed starting XI notifications with followed-player status (`Starting XI` / `On the Bench` / `Not in Squad`), per-entity opt-in/mute controls, and strict duplicate/rate-limit protection.
- **Taskbar Ticker, Floating Island & Highlights Polish:**
  - Rebuilt Floating Island (`FootbarIslandWindow`) on pure Win32 `WS_POPUP` + `DesktopWindowXamlSource`, eliminating non-client white border artifacts and `WindowsAppRuntime 2.7.x` `SystemBackdrop` startup crashes.
  - Dynamic content-fitted taskbar ticker width anchored tightly beside the system tray for crowded taskbars.
  - Command Palette (`Ctrl+K`) club crests, circular player portraits, and bidirectional order-independent match search (`Team A vs Team B` or `Team B vs Team A`).
  - Full-window 16:9 Match Highlights theater overlay with true monitor fullscreen (`AppWindowPresenterKind.FullScreen`) and seamless in-app mobile watch fallback for league-restricted YouTube clips.
  - Per-day league accordion scoping, local kickoff window pills on league headers, live match Share Card score fix (with Spoiler-Free masking), and automatic expansion of followed players' match accordions.
- **Reliability & Support:**
  - Systematic Team ID collision fix eliminating cross-provider legacy ID collisions with automatic preference self-healing.
  - Stripped upstream `Name|ID` pipe suffixes (`Egypt|10255` → `Egypt`) across search results and saved preferences.
  - Added crash-safe inline Microsoft Store rating prompt, `"Report a Bug"` link, and voluntary `"Buy me a coffee"` (Ko-fi) support banner in Settings.

## v1.9.0 — Live Analytics, Retention Hubs & Broadcast Polish

- **Unified Live Standings & Real-Time Movement:** Single always-live standings table with `LIVE` badges on active clubs, live & recent Position (`▲`/`▼`) and Points (`↑ +N` / `↓ -N`) movement pills, competition zone bars, `PointsDeduction` support, double-count protection, and zero-network table movement peeks on Taskbar Ticker & FootballBar Island.
- **Dual-Mode Interactive Knockout Brackets (`Full Tree` & `Detailed`):** Full tournament tree (`Play-offs → R16 → QF → SF → FINAL ← SF ← QF ← R16 ← Play-offs`) fitted cleanly into one viewport with hover forward-path tracing and trophy crown, plus instant toggle to Detailed cards with `Left Path` / `Final` / `Right Path` quick jumps in Competition Hub and Match Center.
- **News & Done-Deal Transfer Market Hub:** Top Stories and confirmed Done-Deal Transfers & Loans with contract duration pills, Club & Player Latest News inside Team Hubs & Player Profiles (with cold-cache resolution), and opt-in Done-Deal Transfer Alerts for followed teams & players.
- **Where to Watch (Official Broadcasters Only):** Regional TV & legal streaming directory in Match Center with a `MENA` preset and official competition rights directory (`beIN SPORTS`, `TOD`, `STARZPLAY`, `Shahid`, `MBC Action`, `Thmanyah`, `ON Sport`) via OTA manifest.
- **Native-First Fixture Difficulty Ratings (FDR):** 5-match Team Hub difficulty strip with color legend preferring native ratings with local standings & Cup fallbacks.
- **2K Store-Studio Social Share Cards & Native Windows Share:** Opaque 2K PNG Match Summary (`1600×960`) & Player Rating (`1440×900`) cards across 3 Studio themes (`Stadium Night`, `Pitch Pulse`, `Matchday Spotlight`) with FootballBar logo lockup and native Windows Share Sheet (`Share...`) attaching caption + Microsoft Store link.
- **Live Match Hype Meter (`1–10` + 🔥 Must-Watch Live):** Client-side live drama scoring surfaced across Schedule, Ticker hover, FootballBar Island, and Match Center with strict Spoiler-Free & Stream Sync compliance.
- **Daily Matchday Agenda & RFC 5545 `.ics` Calendar Export:** Chronological Matchday Agenda tab + one-click standalone `.ics` export for daily agendas and club schedules.
- **Command Palette (`Ctrl+K` / Global `Ctrl+Alt+F`):** Instant keyboard navigation indexing Matches, Teams, Competitions, Players, and Actions without leaving an open Match Center.
- **Stability & Performance Fixes:** Match Center refocus preservation (tray click / taskbar relaunch never overwrites open Match Center), elimination of background live-ticker polling waste + `_matchDetailCache` key fix, and `CustomTickerQueueMatchIds` alert/sync parity.

## v1.8.0 — Matchday Control, Tactical Visuals & Surface Polish

- **Stream Sync Delay (`0s–120s`):** Synchronizes Taskbar Ticker, FootballBar Island, Match Center details, and Windows toast alerts behind live streams with quick `-15s / +15s / Live` Pod controls and instant rolling-buffer rewind.
- **Spoiler-Free Mode:** One-toggle masking across live and finished scores with per-match tap-to-reveal inside Match Center and `Ctrl+Alt+S` shortcut support.
- **Screen-Share, Presentation & Quiet Hours Attention Guard:** Automatically hides the Island during presentations or screen sharing and respects Windows Focus Assist and configurable Quiet Hours.
- **Customizable Global Hotkeys:** Remap all 6 global keyboard shortcuts directly in Settings with validation, live Win32 registration, and one-click Reset to Defaults.
- **Interactive Shot Maps & Attack Momentum Wave:** Visualize xG-scaled shots (with team-distinct On Target colors and filters) and full-match attacking momentum waves inside Match Center.
- **Confirmed/Predicted Lineup Badges & Rich Injury Details:** Shows `Confirmed XI` vs. `Predicted XI` status, specific unavailability types and expected return dates, and clickable unavailable player profiles with cached diagnosis enrichment.
- **Player Search inside Catalog:** Added a `Players` tab in Search & Follow to search, follow, and open player profiles directly.
- **Borderless Island & Taskbar Ticker Opacity:** Smooth edge compositing without outer borders, clip-free overlay resize animations, and an independent `0%–100%` Taskbar Ticker background opacity slider.
- **Backup/Restore & Scrubbed Diagnostic Bundle:** Export and restore full settings/follows as portable `.json` files, and generate a privacy-scrubbed diagnostic `.zip` bundle in one click.
- **Matchday Reliability & UI Refinements:** Preserves full Match Center hydration across Player Profile Back navigation, replaces premature empty-lineup warnings with a loading state, adds match dates to finished fixtures, and strictly restricts Windows alerts to followed entities and pinned matches.

---

See `release-notes/` for detailed release notes of earlier versions (`v1.0.1` through `v1.8.0`).
