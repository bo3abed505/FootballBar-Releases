# Changelog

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

See `release-notes/` for detailed release notes of earlier versions (`v1.0.1` through `v1.7.3`).
