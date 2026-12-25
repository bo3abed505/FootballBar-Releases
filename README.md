# FootballBar — Live Football Scores, Island Overlay & Match Center for Windows

[![Release](https://img.shields.io/github/v/release/bo3abed505/FootballBar-Releases?include_prereleases&style=flat-square)](https://github.com/bo3abed505/FootballBar-Releases/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2011%20%7C%20Windows%2010%20x64-blue?style=flat-square)](https://github.com/bo3abed505/FootballBar-Releases)
[![UI](https://img.shields.io/badge/framework-WinUI%203%20%2F%20Windows%20App%20SDK-0078D7?style=flat-square)](https://github.com/microsoft/WindowsAppSDK)
[![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)](https://github.com/bo3abed505/FootballBar-Releases)
[![Privacy](https://img.shields.io/badge/privacy-Zero%20Data%20Collection-success?style=flat-square)](PRIVACY.md)

<p>
  <a href="https://apps.microsoft.com/detail/9MXH6LDKN9NR" target="_blank"><img src="docs/assets/ms-store-badge.svg" alt="Get it from Microsoft" height="44" /></a>
  <a href="https://ko-fi.com/footballbar"><img src="docs/assets/kofi-button.png" alt="Support FootballBar on Ko-fi" height="44" /></a>
</p>

**FootballBar** (`v2.0.0`) is a 100% standalone native C# and WinUI 3 always-dark desktop utility for **Windows 10 & Windows 11** (now featuring **Appearance Studio** with OLED Pure Black, Windows 11 Mica/Acrylic, and Dynamic Club Accents). Follow live football directly inside your Windows taskbar, glance at a floating top-of-screen dynamic overlay or always-on-top **Matchday Wall**, and dive into full tactical match breakdowns without keeping browser tabs open.

*Note: For zero-breakage backwards compatibility and seamless user data preservation, the underlying binary executable and local data directory remain `FootballTray.exe` and `%LOCALAPPDATA%\FootballTray`.*

---

## Visual Showcase

![FootballBar Hero Taskbar Ticker and Zoomed Loupe on Windows](docs/store-studio/exports/01-footballbar-hero-taskbar.png)
*Native Windows 10 & Windows 11 docked Taskbar Ticker with live club crests, match minute status, `7s` multi-match cycling, and floating Island overlay.*

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/store-studio/exports/02-footballbar-island-gamemode.png" alt="FootballBar Island Compact Pill and Ctrl+Shift+F Click-Through Game Mode with 20% Hover-Ghost Split Comparison" />
      <br />
      <strong>Dynamic Island &amp; Game Mode (<code>Ctrl+Shift+F</code>)</strong> — Compact Pill, <code>6s</code> live event bursts, interactive expanded pod, fullscreen detection, and <code>20%</code> hover-ghost click-through opacity across multi-monitor setups.
    </td>
    <td width="50%" valign="top">
      <img src="docs/store-studio/exports/03-footballbar-match-center.png" alt="FootballBar Match Center with Interactive Tactical Pitch Lineups, Split Comparison Stats, and Dark-Mode Goal Replays" />
      <br />
      <strong>Match Center &amp; Tactical Lineups</strong> — Interactive pitch formations with player portraits and ratings, side-by-side split stats (xG, possession, shots), and built-in dark-mode highlights &amp; goal replays.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/store-studio/exports/04-footballbar-commentary-autorotate.png" alt="FootballBar Live Play-by-Play Commentary with Expected Goals Badges, VAR Updates, and Enriched Tactical Pulse" />
      <br />
      <strong>Live Play-by-Play, VAR &amp; Smart Auto-Rotate</strong> — Real-time commentary filtered by <code>All / Key Moments / Shots</code> with xG pills, penalty shootout strips, Enriched Tactical Pulse recaps, and automatic followed-match rotation.
    </td>
    <td width="50%" valign="top">
      <img src="docs/store-studio/exports/05-footballbar-hubs-player-alerts.png" alt="FootballBar Competition Hubs, Standings, Follow Player Profiles, and Native Windows Toast Alert Controls" />
      <br />
      <strong>Team &amp; Competition Hubs + Follow Player</strong> — League standings, leaders, knockout brackets, player profiles, per-player custom notification rules, and native Windows toast &amp; audio alerts.
    </td>
  </tr>
</table>

---

## Key Features (`v1.0–v2.0.0`)

- **Appearance Studio (OLED Black, Mica/Acrylic Glass & Dynamic Club Accents)**: Customize your surface (`Midnight Dark`, `OLED Pure Black`, `Windows 11 Mica`, `Frosted Acrylic`) and live accent palette (`Default`, `Windows Auto Accent`, curated football presets, or `Dynamic Club Accent` synced to your #1 followed club with WCAG contrast clamping and universal golden favorite stars).
- **Matchday Wall (`2×2` / `3×2` Always-on-Top Pop-Out Mini-Grid)**: Glanceable multi-match scoreboard window with followed/pinned Base Tier + optional `Auto-Fill Live`, drag-and-drop tile reordering, automatic `2×2` → `3×2` expansion, club crests, and quick launch from the Matches toolbar, system tray, or Command Palette (`Ctrl+K`).
- **Native Taskbar Ticker (Windows 10 & Windows 11)**: Docked via native Win32 XAML Island (`DesktopWindowXamlSource`) with dynamic content-fitted width right-anchored beside your system tray. Displays live scores, match minutes, club crests, and preemption bursts using an always-dark WinUI 3 design—no browser tabs or heavy web shells.
- **Ticker Scopes & Mouse-Wheel Cycling**: Hover over the taskbar score ticker or FootballBar Island and scroll your mouse wheel (`Up` = Previous, `Down` = Next) to flip between matches. Supports strictly scoped ticker modes: `FollowedLive`, `AllFollowed`, `AllLive`, and `CustomQueue`.
- **Smart Auto-Rotate Priority**: Automatically cycles through what matters most using deterministic priority tiers: `Followed Live` -> `All Followed Today` -> `All Live` -> `Idle`.
- **FootballBar Island & Click-Through Game Mode**:
  - **Compact Pill & Interactive Expanded Pod**: Top-of-screen floating live pill with `6s` live event bursts for goals, VAR checks, and red cards, plus quick expand-on-demand controls.
  - **`Ctrl+Shift+F` Click-Through Game Mode**: Toggles mouse pass-through (`20%` hover-ghost opacity when moving the cursor over the overlay) alongside automatic fullscreen window detection so HUD elements never block gameplay or spreadsheets.
  - **Follow Cursor Multi-Monitor Targeting**: Follows your active screen or pins cleanly to a chosen monitor identified by hardware EDID display names.
- **Match Center Deep Dive**:
  - **Interactive Tactical Pitch Lineups**: Visual formation layouts featuring player portraits, live ratings, goal/assist icons, bookings, and substitutions.
  - **Split Comparison Stats**: Side-by-side telemetry bars for expected goals (`xG`), possession, total shots, shots on target, passes, and corners.
  - **Live Play-by-Play & VAR Feed**: Timestamped commentary with `All / Key Moments / Shots` filter pills and per-chance `xG` tags.
  - **Enriched Tactical Pulse & Penalty Shootout Strip**: Analytical narrative cards with MOTM honors, table context, 5-match form summaries, and live penalty shootout kick-by-kick strips.
  - **Dark-Mode Highlights Theater & Goal Replays**: Full-window 16:9 highlights overlay with true monitor fullscreen (`Esc` to exit) and seamless in-app playback alongside one-click goal replay search cards inside Match Center.
- **Team Hubs, Competition Hubs & Player Profiles**: Browse upcoming fixtures with 5-match Fixture Difficulty Ratings (`FDR`), club form, unified live "as it stands" league tables with real-time position & points movement, statistical leaders, dual-mode interactive knockout brackets (`Full Tree` & `Detailed`), and individual player stats & latest club/player news.
- **News, Done-Deal Transfers, Matchday Agenda & `.ics` Export**: Stay current with Top Stories and confirmed Done-Deal Transfers & Loans (plus opt-in transfer alerts), plan ahead with the Daily Matchday Agenda and one-click RFC 5545 `.ics` calendar exports, check regional **Where to Watch** official broadcasters, track the **Match Hype Meter**, export crisp **2K Store-Studio Share Cards**, and jump anywhere via the **Command Palette** (`Ctrl+K` / `Ctrl+Alt+F`).
- **Follow Player, Confirmed Lineup Alerts & Volume-Aware Audio Engine**: Follow specific players alongside favorite clubs and competitions with confirmed starting XI lineup alerts (`Starting XI` / `On the Bench` / `Not in Squad`), `0%–100%` `MediaPlayer` volume scaling, selectable Sound Packs (`Stadium`, `Classic`, `Broadcast`, `Windows Default`), per-entity alert profiles & `SoundOverride`, custom `.mp3`/`.wav`/`.m4a` goal horn uploads, native Windows toast notifications, and Do Not Disturb awareness.
- **100% Standalone Native Privacy Architecture**: Runs entirely in native C# (`.NET 10`) on your machine with encrypted HTTPS live telemetry retrieval, local preferences/cache in `%LOCALAPPDATA%\FootballTray`, zero tracking, zero ads, and zero accounts.

---

## Downloads & Distribution Formats

Visit the [Official Releases Page](https://github.com/bo3abed505/FootballBar-Releases/releases/latest) to download **v2.0.0**:

| Package | Filename | Best For |
| :--- | :--- | :--- |
| **One-Click Installer** | `FootballTray-Setup-v2.0.0-win-x64.exe` | Recommended for most users. Interactive always-dark setup to `%LOCALAPPDATA%\Programs\FootballBar` with optional shortcuts and auto-start. |
| **Portable Archive** | `FootballTray-v2.0.0-win-x64.zip` | Standalone portable edition. Extract anywhere and launch `FootballTray.exe` with zero installation. |
| **Microsoft Store Package** | `FootballTray-v2.0.0-win-x64.msix` | Packaged Desktop Bridge container for Microsoft Partner Center and Microsoft Store distribution. |

All builds are self-contained x64 packages. No separate `.NET` runtime or Windows App SDK installation is required.

---

## Getting Started

### Installation via Setup Wizard
1. Download `FootballTray-Setup-v2.0.0-win-x64.exe`.
2. Run the setup executable to extract FootballBar into `%LOCALAPPDATA%\Programs\FootballBar`.
3. Choose your preferences (Desktop shortcut, Start Menu shortcut, Windows Startup).
4. Click **Finish & Launch** to start FootballBar.

### Portable Mode
1. Download `FootballTray-v2.0.0-win-x64.zip`.
2. Extract the archive into any folder of your choice.
3. Run `FootballTray.exe`.

---

## System Requirements

- **Operating System**: Windows 11 64-bit (Build 22000+) or Windows 10 64-bit (Build 17763+).
- **Processor**: x64 (AMD64 / Intel 64-bit).
- **Network**: Internet connection for live sports telemetry retrieval.
- **Runtimes**: None required (`.NET 10` and Windows App SDK dependencies are bundled self-contained).

---

## Privacy & Security

FootballBar is built with an uncompromising commitment to local privacy:
- **Zero Personal Data Collection**: No accounts, usernames, IP logging, emails, or hardware IDs are collected or transmitted.
- **Local On-Device State**: Followed teams, competitions, followed players, audio/notification profiles, and temporary caches stay strictly on disk at `%LOCALAPPDATA%\FootballTray\`.
- **Encrypted Communication**: All live telemetry requests and release-manifest checks use encrypted HTTPS connections.
- Read our full [Privacy Policy](PRIVACY.md) for complete disclosures.

---

## Developer & Build Guide

### Prerequisites
- [.NET 10.0 SDK](https://dotnet.microsoft.com/) with the Windows Desktop workload.
- PowerShell 7 (`pwsh`) or Windows PowerShell 5.1.

```pwsh
# Clone the repository
git clone https://github.com/bo3abed505/FootballBar-Releases.git
cd FootballBar-Releases

# Build the solution (warnings treated as errors)
dotnet build FootballTray.sln -c Release /p:TreatWarningsAsErrors=true

# Run the automated test suite
dotnet test tests/FootballTray.Client.Tests/FootballTray.Client.Tests.csproj -c Release

# Package the official release bundle (produces .exe, .msix, .zip, and manifests)
pwsh -NoProfile -ExecutionPolicy Bypass -File .\scripts\publish-release.ps1 -Version 2.0.0
```

---

## Legal & Fair-Use Disclaimer

FootballBar is an independent, open-source sports utility for personal informational and entertainment use. It is not affiliated with, authorized by, sponsored by, or endorsed by FIFA, UEFA, the Premier League, LaLiga, CAF, AFC, or any football club, league, or governing body. All team names, crests, competition titles, and trademarks referenced are the property of their respective owners and are utilized under nominative fair use for identification purposes only.

---

## Community & Support

- **Releases & Changelogs**: [GitHub Releases](https://github.com/bo3abed505/FootballBar-Releases/releases)
- **Issue Tracker & Feature Requests**: [GitHub Issues](https://github.com/bo3abed505/FootballBar-Releases/issues)
- **Privacy Disclosures**: [PRIVACY.md](PRIVACY.md)
