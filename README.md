# SSF Play

SSF Play is a set of macOS apps that run the Windows games in your own Steam library on an Apple Silicon Mac. Each app starts one game. Behind the apps is one shared runtime: Wine 11.0 running under Apple's Rosetta 2, with DXMT to translate Direct3D 10/11 to Metal, an accelerator for old 32-bit games, and a small native window that shows the Steam client. The games are not included: you sign in with your own Steam account and install what you own.

This repository holds no code. It is the place for this description, the downloads of the free Community Build, and problem reports. The apps' own programs are not open source; which parts are, and where their source is, is under [Open-source components and source](#open-source-components-and-source).

SSF Play is not affiliated with Valve, Activision, Take-Two Interactive, CodeWeavers or Apple, and is not endorsed by any of them. Please read [Limits](#limits) before you download or buy.

## What you need

| | Requirement | Note |
|:-:|---|---|
| 💻 | **A Mac with Apple silicon** | M1 or later. Intel Macs are not supported. |
| 🖥️ | **macOS 27** | Tested on the macOS 27 beta only. |
| 🔁 | **Rosetta 2** | If it is missing, the app installs it for you with one click. |
| 🌐 | **An internet connection** | On its first start Steam downloads about 1.4 GB. |
| 💾 | **Free disk space** | About 0.5 GB for the app, 1.4 GB for Steam, plus your games. |
| 👤 | **Your own Steam account** | And the games in it: no game is included. |

Nothing else has to be installed: no Homebrew, no Xcode, no extra tools.

## Compatibility

I tested on one machine: a MacBook Pro with an M5 Max, on the macOS 27 beta. The status column is a description of how each game played there. The only frame-rate figure is the one below the table. You must own each game yourself, on Steam or, where the table says so, on Battle.net; the names are here only to say what runs.

| App | Runs (you must own it) | Type | Direct3D goes through | Status |
|---|---|---|---|---|
| `SSF Play CS2.app` | Counter-Strike 2 | 64-bit, Direct3D 11 | D3DMetal once you have installed it yourself, DXMT until then | Smooth |
| `SSF Play BO2.app` | Call of Duty: Black Ops II, campaign | 32-bit, Direct3D 11 | 32-bit DXMT, with the x87 accelerator | Smooth |
| `SSF Play BO2 MP.app` | Call of Duty: Black Ops II, multiplayer (bots and custom games) | 32-bit, Direct3D 11 | 32-bit DXMT, with the x87 accelerator | Smooth |
| `SSF Play BO2 Zombies.app` | Call of Duty: Black Ops II, Zombies | 32-bit, Direct3D 11 | 32-bit DXMT, with the x87 accelerator | Smooth |
| `SSF Play MW3.app` | Call of Duty: Modern Warfare 3 (2011), campaign and Special Ops | 32-bit, Direct3D 9 | Wine's wined3d on OpenGL, with the x87 accelerator | Smooth |
| `SSF Play MW2CR.app` | Call of Duty: Modern Warfare 2 Campaign Remastered, campaign (from Battle.net, not from Steam) | 64-bit, Direct3D 11 | DXMT | Smooth |
| `SSF Play BOCW.app` | Call of Duty: Black Ops Cold War (Campaign; in Multiplayer **only Custom Games against bots — never public or ranked matchmaking**: extremely high VAC / Game Ban risk) | 64-bit, Direct3D 12 | Apple D3DMetal (required; you install it yourself) | Smooth (known issue) |
| `SSF Play Ghosts.app` | Call of Duty: Ghosts, campaign | 64-bit, Direct3D 11 | D3DMetal once you have installed it yourself, DXMT until then (DXMT untested) | Smooth (known issues) |
| `SSF Play Ghosts MP.app` | Call of Duty: Ghosts, multiplayer / Squads / Extinction (**servers empty — untested**) | 64-bit, Direct3D 11 | D3DMetal once you have installed it yourself, DXMT until then | Included (untested) |
| `SSF Play BO3.app` | Call of Duty: Black Ops III (Campaign tested smooth; **Multiplayer & Zombies untested**) | 64-bit, Direct3D 11 | DXMT | Smooth (Campaign) |

The statuses are what I saw while playing the games on the test machine.

Measured by the developer on a MacBook Pro (M5 Max): Call of Duty: Black Ops II (campaign, multiplayer and Zombies) and Call of Duty: Modern Warfare 3 run at about 90 frames per second at 2560×1600 with the highest graphics settings. This is what one machine showed, not a controlled benchmark; other Macs will differ.

One more app, for Grand Theft Auto V, is in testing and not released: no download contains it.

If you run one of the apps on another Mac, a [compatibility report](https://github.com/Starry-Sky-Federation/ssf-play/issues/new?template=compatibility_report.yml) helps: every status above comes from a single machine. The same form takes a request for a game that has no app yet.

## Known issues

- **`SSF Play BO3.app` (Campaign tested smooth with no bugs; Multiplayer & Zombies untested):**
  - Campaign runs smoothly with no bugs on the included open-source DXMT (`v0.81`). The app is fixed to DXMT (it does not use Apple D3DMetal, which crashes on level load in this title).
  - **Multiplayer and Zombies have not been tested by the developer yet.** Avoid public VAC matchmaking and test with a secondary account first if you try online modes.
  Details: <https://play-docs.ssf.network/games/black-ops-3/>.
- **`SSF Play Ghosts.app` (Campaign tested smooth on M5 Max max settings) & `SSF Play Ghosts MP.app` (servers empty — untested):**
  1. `SSF Play Ghosts.app` (`209160`): under Apple D3DMetal, **cutscenes and the campaign mission-select screen** display a green screen (in-game campaign gameplay itself runs smoothly at max settings on M5 Max); open-source DXMT has not been tested yet for this title.
  2. `SSF Play Ghosts.app` (`209160`): maximum in-game resolution is limited to the scaled resolution selected in macOS Display settings (HiDPI has no effect).
  3. `SSF Play Ghosts MP.app` (`209170`, Multiplayer / Squads / Extinction): online servers are currently empty, so multiplayer remains untested by the developer. Avoid public VAC matchmaking; stick to Squads (bots) or private matches on a secondary account first.
  Details: <https://play-docs.ssf.network/known-issues/>.
- **`SSF Play BOCW.app`:**
  - **SEVERE WARNING — Multiplayer only in Custom Games against bots:** never join public or ranked matchmaking; it carries an extremely high risk of a permanent VAC / Steam Game Ban, and because the PC version is always-online, a permanent ban locks you out of the entire game including the single-player Campaign.
  - Known bug: the optional HD Texture Pack cannot be downloaded. Skip it and play with standard textures.
- Fixed in 1.1.1: `SSF Play MW2CR.app` froze when the third mission of its game started, and on the macOS 27 beta the whole display could freeze with it. The app now runs the game on DXMT, with a cap on tessellation, and no longer uses Apple's D3DMetal. Details: <https://play-docs.ssf.network/known-issues/>.
- While you play, use an English keyboard input source (ABC, for example). A Chinese or Japanese input method takes some keys for itself, the space bar among them, and the game then does not get them.

## Editions

| | Community Build | Full edition |
|---|---|---|
| Price | Free | Shown as $10 and charged as ¥1,500 JPY, once; checkout shows the amount in your local currency |
| Apps | `SSF Play CS2.app` | All ten apps in the table above |
| x87 accelerator | No | Yes |
| 32-bit DXMT | No | Yes |
| Disk image | `SSF-Play-Community-<version>.dmg` | `SSF-Play-<version>.dmg` |
| Where to get it | The [Releases](https://github.com/Starry-Sky-Federation/ssf-play/releases) of this repository | <https://play.ssf.network> |

- **Community Build.** One app, `SSF Play CS2.app`, and a `Read Me.txt`. Its runtime leaves out the x87 accelerator and the 32-bit DXMT; only the old 32-bit games need those, and their apps are not in this build. Use it to find out whether SSF Play runs on your Mac.
- **Full edition.** All ten apps and the complete runtime, with a `Read Me.txt`. It is sold at <https://play.ssf.network>; the terms are at <https://play.ssf.network/legal>. It is not available from this repository.

Both disk images are signed with a Developer ID and notarised by Apple, and the notarisation ticket is stapled to each image. Each release here gives the SHA-256 of its disk image; compare it with the output of `shasum -a 256` on the file you downloaded.

All apps share one runtime, one Steam and one library. A Mac that has the full runtime is not downgraded by opening the Community Build; installing the full edition over the Community Build upgrades the runtime.

## Installing

You need an Apple Silicon Mac with macOS 27 (a beta at the time of writing, and the only version tested), your own Steam account, and the games in its library. Allow about 0.5 GB for the app that carries the runtime, the same again for the copy that the setup makes, about 1.4 GB for the Steam client, and the size of each game.

1. Install Rosetta 2 if it is missing: `softwareupdate --install-rosetta --agree-to-license` in Terminal. The apps check for it and show this command if it is not there.
2. Open the disk image and drag the apps onto the Applications shortcut. With the full edition, drag all ten: only `SSF Play CS2.app` carries the runtime (about 0.5 GB). The other nine are under 2 MB each and take the runtime from it on their first run.
3. Open any of the apps. macOS shows its usual question for an app downloaded from the internet; confirm it. The first-time setup then takes a few minutes and runs once. It copies the runtime to `~/Library/Application Support/SSF Play`, asks once, in `SSF Play CS2.app`, `SSF Play BOCW.app`, `SSF Play Ghosts.app` or `SSF Play Ghosts MP.app`, whether to install Apple's D3DMetal (press Return to carry on with the open-source DXMT), creates an isolated Windows environment and installs Steam.
4. Sign in with your own Steam account in the window that opens, and install the game from your library. A freshly installed Steam first updates itself (about 1.4 GB). Opening an app whose game is not yet installed (and owned) automatically opens Steam's Install dialog, and any required third-party EULA pops up automatically so you can review and accept it yourself. Once the game is installed, press `F9` or open the app again to start it. Press **`F2`** at any time to switch between open Steam windows (see [Hotkeys](#hotkeys)).

`SSF Play MW2CR.app` is for a game from Battle.net. Its first run installs Battle.net in place of Steam, in a Windows environment of its own, and you sign in with your own Battle.net account.

`SSF Play BOCW.app` is DirectX 12 only and requires Apple's D3DMetal (below). If the game is already installed and D3DMetal is still missing, the app prompts you to install it before launching the game.

### Apple D3DMetal (optional for `SSF Play CS2.app`, `SSF Play Ghosts.app` and `SSF Play Ghosts MP.app`, required for `SSF Play BOCW.app`)

D3DMetal is not included and the apps never download it: Apple's licence lets only you download it, for evaluation. If you want it (or to play Black Ops Cold War), download it from Apple yourself (free; Apple asks you to sign in with your Apple ID). The file you need is the evaluation environment of Game Porting Toolkit 4.0 beta 4, `Evaluation_environment_for_Windows_games_4.0_beta_4.dmg`, about 51 MB:

<https://download.developer.apple.com/Developer_Tools/Evaluation_environment_for_Windows_games_4.0_beta_1/Evaluation_environment_for_Windows_games_4.0_beta_4.dmg>

The whole toolkit, `Game_Porting_Toolkit_4.0_beta_4.dmg` (about 130 MB), contains the same and works too: <https://download.developer.apple.com/Developer_Tools/Game_Porting_Toolkit_4.0_beta_1/Game_Porting_Toolkit_4.0_beta_4.dmg>. If the addresses no longer work, sign in at <https://developer.apple.com/download/all/> and search for Evaluation environment for Windows games. Then choose the DMG when the setup asks, or later with `F7` → `Install D3DMetal` in `SSF Play CS2.app`, `SSF Play BOCW.app`, `SSF Play Ghosts.app` or `SSF Play Ghosts MP.app`. Before installing, the app shows you Apple's licence for D3DMetal, the Software License Agreement for Game Porting Toolkit. To move to a newer build, download it and use `F7` → `Update D3DMetal`. Apple's Metal Shader Converter is not needed.

The setup guide with every dialog, and notes on each game, are in the documentation: <https://play-docs.ssf.network>.

## Hotkeys

These work in the Steam window of an app. Every other key goes to Steam.

| Key | Action |
|---|---|
| `F9` | Start this app's game |
| `F8` twice | Turn the x87 accelerator on or off (32-bit games only; restarts Steam) |
| `F7` | Diagnostics panel: checks each part of the chain; lets you switch Steam accounts (`Switch Steam account…`); in `SSF Play CS2.app`, `SSF Play BOCW.app`, `SSF Play Ghosts.app` and `SSF Play Ghosts MP.app` you can install D3DMetal from there, from your own Game Porting Toolkit download, and later update it from a newer one |
| `F6` | Show the graphics layer in use. It is fixed per app: `SSF Play CS2.app`, `SSF Play Ghosts.app` and `SSF Play Ghosts MP.app` use D3DMetal once you have installed it (DXMT until then), and `SSF Play BOCW.app` requires D3DMetal. Pressed twice in any of these apps, it starts the installation of D3DMetal while that is missing (restarts Steam) |
| `F5` | Reconnect, refresh, and snap back to Steam's main window |
| **`F2`** | **Switch Steam windows** (Game Properties, DLC, Settings, Steam Guard, Chat, etc. — hidden menus and tooltips are skipped automatically) |
| `⌘V` / `⌘A` / `⌘C` / `⌘X` / `⌘Z` | Standard macOS clipboard and editing shortcuts in Steam text fields (`⌘V` pastes passwords and fills multi-box Steam Guard codes; `⌘C` is disabled on password fields; `⌘⇧Z` redoes) |

> **Important — Switching Steam windows with `F2` & switching Steam accounts:**
> - **By default, the window stays on Steam's main window** — chat windows, friends lists, advertisements, special offers and news pop-ups will **not** jump in front of it.
> - **Sign-in windows and blocking confirmation dialogs appear automatically:** Steam sign-in windows (in all seven supported languages) and required modals (such as a third-party **EULA / licence agreement**, an **Install wizard**, a **CD key**, or a **launch option** prompt) pop up automatically so you can review and interact with them, then return to Steam's main window once closed.
> - **Use `F2` for any other Steam window:** whenever you open Game Properties, DLC, Steam Settings, Steam Guard or Chat, press **`F2`** to cycle to it. Press **`F5`** at any time to refresh and return straight to Steam's main window.
> - **Switching Steam accounts:** choose **`Switch Steam account…`** from the globe menu in the macOS menu bar (or press **`F7`** and click **`Switch Steam account…`**). SSF Play clears Steam's auto-login while keeping your saved accounts in Steam's one-click account chooser and restarts Steam at the sign-in screen.

Each app writes a log to `~/Library/Logs/<App name>.log`, for example `SSF Play CS2.log`. Settings for one app can be put in `~/Library/Application Support/SSF Play/<App name>.env` as `export NAME=value` lines.

## Languages

Dialogs and the window title are in one of seven languages: English, Simplified Chinese (简体中文), Traditional Chinese (繁體中文), Japanese (日本語), French (Français), German (Deutsch) or Spanish (Español). Without a choice they follow the first language in the system's language list, and fall back to English for any other language.

To choose, use the language menu: while the Steam window is in front, the app's menu bar has a menu with a globe as its title, with "Follow system" and the seven languages. The choice is kept in `~/Library/Application Support/SSF Play/language` and holds for all apps; the window title changes at once, the dialogs from the next one on.

The environment variable `SSFPLAY_LANG` (`en`, `zh-Hans`, `zh-Hant`, `ja`, `fr`, `de`, `es`) overrides both, for example as a line `export SSFPLAY_LANG=ja` in the app's `.env` file. The order is `SSFPLAY_LANG`, then the saved choice, then the system's list. The `.env` file is read only after the Rosetta check and the first-time setup, so those dialogs do not follow a language that is set there. While the variable is set, the menu marks the forced language and its entries cannot be chosen.

## How it works

- **Wine through Rosetta 2.** Wine lets Windows programs run on other systems without Windows. The runtime is Wine 11.0, built from the sources that CodeWeavers publishes for CrossOver 26.3.0, with seven patches. It is an x86_64 program, as the games are, so Rosetta 2 translates it together with the game.
- **Windows Media Foundation & hardware H.264 decoding.** Starting in 1.4.1, the runtime includes Wine's `winegstreamer` module backed by a minimal LGPL build of GLib 2.78.0 and GStreamer 1.24.4 with macOS `applemedia` (VideoToolbox hardware H.264 decoding and AudioToolbox audio decoding), resolving "Windows Media Feature Pack Missing" errors in Windows games.
- **Direct3D on Metal.** Windows games draw with Direct3D; a Mac draws with Metal. DXMT translates Direct3D 10 and 11, comes with the apps and is the default. It is built from source, without changes, at tag `v0.81` (`ca4f7fb`). For 64-bit games there is a second choice, Apple's D3DMetal, which also supports Direct3D 12. It is not in any SSF Play download and the apps do not fetch it: you download Apple's Game Porting Toolkit with your own Apple ID, and the app installs D3DMetal from that file after showing you Apple's licence. Direct3D 9 uses Wine's own wined3d.
- **x87 accelerator** (full edition). Rosetta translates x87 floating-point code slowly, and old 32-bit game engines use a lot of it. athei's x87sidecar takes that translation over inside the 32-bit Wine processes. On the test machine a 32-bit x87 micro-benchmark loop takes 3419 ms without it and 215 ms with it (about 16 times faster, identical results). That is a micro-benchmark of x87 code, not a game frame rate; how much a game gains has not been measured, and 64-bit games do not go through it.
- **Steam window.** On macOS 27 Wine cannot draw Steam's own window; it stays black. The interface itself is rendered correctly by Steam's built-in browser, so a small native program reads the picture through that browser's debug port and sends mouse and keyboard input back. The game draws in its own window as usual. What this port is open to, and what not, is in [SECURITY.md](SECURITY.md).
- **One runtime, several apps.** The runtime, the Windows environment and Steam live in one data directory, `~/Library/Application Support/SSF Play`, and are set up once. Each app is a launcher with the settings of its game, so no extra tools have to be installed and no settings have to be changed by hand.

## Limits

- **No game content.** Nothing here contains game files. You need your own Steam account and you must own each game on Steam.
- **Trademarks.** Steam and Counter-Strike are trademarks of Valve Corporation. Call of Duty is a trademark of Activision Publishing, Inc. Battle.net is a trademark of Blizzard Entertainment, Inc. Grand Theft Auto is a trademark of Take-Two Interactive Software, Inc. SSF Play is not affiliated with them and not endorsed by them.
- **Anti-cheat.** Running a game through a compatibility layer carries a low but non-zero risk of a ban. SSF Play does not bypass, disable or modify any anti-cheat. FACEIT and other kernel-level anti-cheat systems are not supported. Try with a secondary account first.
- **Rosetta 2.** The runtime depends on Rosetta 2. Apple has said that from macOS 28 on, Rosetta stays only for some older games. I do not promise support for macOS 28 or later.
- **macOS 27 is a beta.** A graphics crash may come from the system and not from this project.
- **No Apple Game Porting Toolkit components.** Neither this repository nor any SSF Play download contains D3DMetal or any other Apple component, and the apps download none. If you install D3DMetal yourself, complying with Apple's licence is up to you.
- **Apple Silicon only.**

Also:

- I tested on a single machine. Other chips and other macOS versions are unverified.
- The Steam window uses Steam's own debug port, bound to `127.0.0.1` on a random port. Other programs running on the same Mac can find that port. See [SECURITY.md](SECURITY.md).
- The Windows environment is kept apart from your files (drive `Z:` and the user folders do not lead out of it), but it is not a sandbox.

## Open-source components and source

SSF Play is built on Wine and DXMT, which are open source. The apps' own programs are not: the launcher and setup scripts, the Steam window and the packaging are proprietary. They are not offered under an open-source licence, and the apps that contain them are covered by the terms at <https://play.ssf.network/legal>. See [LICENSE.md](LICENSE.md).

- **Wine, GLib, GStreamer and DXMT are under LGPL-2.1-or-later.** DXMT's `winemetal.so` links LLVM 15.0.7, which is under Apache-2.0 WITH LLVM-exception. x87sidecar is under the MIT licence.
- **What SSF Play changes and how it builds them is public**, as the LGPL asks: the seven patches to Wine, the build-time Python 3.12+ patch to GLib's `gdbus-codegen`, and the scripts that build Wine, GLib/GStreamer, DXMT and the libraries Wine uses. DXMT's source is not changed.
- **Where the source is.** In the same place as the disk images, at `https://play.ssf.network/source/`, as three archives (plus `gvdb-0854af0fdb6d527a8d1999835ac2c5059976c210.tar.gz` for GLib's `gvdb` subproject):
  - [`crossover-sources-26.3.0.tar.gz`](https://play.ssf.network/source/crossover-sources-26.3.0.tar.gz): the Wine, GLib 2.78.0 and GStreamer 1.24.4 sources as CodeWeavers publishes them, unchanged (sha256 `ac99c8ca4b3848f3e81784135f023df266b61c2345726ea55a50b3e030dd6872`);
  - [`dxmt-v0.81-src.tar.gz`](https://play.ssf.network/source/dxmt-v0.81-src.tar.gz): the unmodified DXMT source at tag `v0.81`, commit [`ca4f7fb`](https://github.com/3Shain/dxmt/tree/ca4f7fb1865e8b5bf4e09026ed1763898b2e6709), with its submodules;
  - [`ssf-play-lgpl-sources-1.5.1.tar.gz`](https://play.ssf.network/source/ssf-play-lgpl-sources-1.5.1.tar.gz): the patches and the build scripts, for version 1.5.1.

  The content of the third archive is also the repository [ssf-play-lgpl-sources](https://github.com/Starry-Sky-Federation/ssf-play-lgpl-sources). The three archives are also attached to every release of the Community Build in this repository, so the free download has its source next to it as well.
- **The libraries that come with the runtime.** The runtime carries libraries built with MacPorts. Those of eight projects are under the LGPL: gettext, gmp, gnutls, libiconv, libidn2, libtasn1, libunistring and nettle. The rest are under permissive licences, or offer one as a choice. The source archives of all of them, 20 files, are offered in the same place, unchanged, at `https://play.ssf.network/source/<file name>`. Where each archive comes from upstream, and the commits of the Portfiles the libraries were built with, are recorded in `share/licenses/BUNDLED-PORTS.txt` inside the disk image, together with the size and sha256 of each archive.

  <details>
  <summary>The 20 files, for version 1.5.1</summary>

  | Port | Licence the port declares | Source archive |
  |---|---|---|
  | brotli | MIT | [`brotli-1.2.0.tar.gz`](https://play.ssf.network/source/brotli-1.2.0.tar.gz) |
  | bzip2 | BSD | [`bzip2-1.0.8.tar.gz`](https://play.ssf.network/source/bzip2-1.0.8.tar.gz) |
  | freetype | FreeType License or GPL-2 | [`freetype-2.14.3.tar.xz`](https://play.ssf.network/source/freetype-2.14.3.tar.xz) |
  | freetype | FreeType License or GPL-2 | [`freetype-doc-2.14.3.tar.xz`](https://play.ssf.network/source/freetype-doc-2.14.3.tar.xz) |
  | gettext-runtime | LGPL-2.1+ or GPL-3+ | [`gettext-1.0.tar.xz`](https://play.ssf.network/source/gettext-1.0.tar.xz) |
  | gmp | LGPL-3+ | [`gmp-6.3.0.tar.bz2`](https://play.ssf.network/source/gmp-6.3.0.tar.bz2) |
  | gnutls-devel | LGPL-2.1+ and GPL-3+ | [`gnutls-3.8.13.tar.xz`](https://play.ssf.network/source/gnutls-3.8.13.tar.xz) |
  | libffi | MIT | [`libffi-3.4.8.tar.gz`](https://play.ssf.network/source/libffi-3.4.8.tar.gz) |
  | libiconv | LGPL-2+ or GPL-3+ | [`libiconv-1.19.tar.gz`](https://play.ssf.network/source/libiconv-1.19.tar.gz) |
  | libidn2 | LGPL-2.1+ or GPL-3+ | [`libidn2-2.3.8.tar.gz`](https://play.ssf.network/source/libidn2-2.3.8.tar.gz) |
  | libinotify | MIT | [`libinotify-kqueue-20240724.tar.gz`](https://play.ssf.network/source/libinotify-kqueue-20240724.tar.gz) |
  | libpcap | BSD | [`libpcap-1.11.0.tar.gz`](https://play.ssf.network/source/libpcap-1.11.0.tar.gz) |
  | libpng | libpng licence (zlib-style) | [`libpng-1.6.58.tar.xz`](https://play.ssf.network/source/libpng-1.6.58.tar.xz) |
  | libsdl2 | zlib | [`SDL2-2.32.10.tar.gz`](https://play.ssf.network/source/SDL2-2.32.10.tar.gz) |
  | libtasn1 | LGPL-2.1+ or GPL-3+ | [`libtasn1-4.21.0.tar.gz`](https://play.ssf.network/source/libtasn1-4.21.0.tar.gz) |
  | libunistring | LGPL-3+ or GPL-2+ | [`libunistring-1.4.2.tar.gz`](https://play.ssf.network/source/libunistring-1.4.2.tar.gz) |
  | nettle | LGPL-2.1+ | [`nettle-3.10.2.tar.gz`](https://play.ssf.network/source/nettle-3.10.2.tar.gz) |
  | p11-kit | Permissive (BSD-3-Clause upstream) | [`p11-kit-0.26.5.tar.xz`](https://play.ssf.network/source/p11-kit-0.26.5.tar.xz) |
  | zlib | zlib | [`zlib-1.3.2.tar.xz`](https://play.ssf.network/source/zlib-1.3.2.tar.xz) |
  | zstd | BSD or GPL-2 | [`zstd-1.5.7.tar.gz`](https://play.ssf.network/source/zstd-1.5.7.tar.gz) |

  </details>
- **The complete list** of components, with versions, licences and source addresses, is [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md). The paths it names below `patches/` and `scripts/` are in the third archive and in the source repository, not in this one. It was written before the library archives were copied to this site, and it still says that they are offered only by their projects and by the MacPorts mirror; those addresses remain valid, and the copies here are in addition to them. Every runtime carries the same file together with the licence texts, in `share/licenses/`: in a disk image that is `SSF Play CS2.app/Contents/Resources/wine/share/licenses/`, and after the first-time setup `~/Library/Application Support/SSF Play/wine/share/licenses/`.
- **You may modify the LGPL components** and use your own builds of them in the installed runtime, `~/Library/Application Support/SSF Play/wine`; the terms of use do not restrict that. The `README.txt` in the third archive gives the steps.

## Feedback

- **Problems, compatibility reports and requests for a game that has no app yet:** the [Issues](https://github.com/Starry-Sky-Federation/ssf-play/issues) of this repository. The forms ask for what is needed. A request is noted, not promised. [SUPPORT.md](SUPPORT.md) says where to find the log, the version stamp and the diagnostics panel, and what is not supported.
- **Purchases, download links and refunds:** <support@ssf.network>. Please do not put order details into a public issue.
- **Security problems:** <security@ssf.network>, not a public issue. See [SECURITY.md](SECURITY.md).

This repository takes reports and requests, not code: there is nothing here to send a pull request against. Changes to the LGPL parts belong to their own projects, or to the source repository named above. Conduct in the issues: [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Support SSF

Support SSF — not just SSF Play — on [GitHub Sponsors](https://github.com/sponsors/eztakesin) or [Ko-fi](https://ko-fi.com/eztakesin). Tips also help [S.S.F Exchange](https://exchange.ssf.network) and other SSF projects.

SSF Play is made by one person. If it has been useful to you, you can send a donation in cryptocurrency to one of the addresses below: scan the code with your wallet, or copy the address from the box next to it. The same addresses, each with a copy button and in seven languages, are at <https://play.ssf.network/donate>.

These addresses are not a checkout. A transfer here does not produce a download link; the full edition is sold at <https://play.ssf.network>.

<!-- donate:start (written by scripts/gen-donate.mjs of the website's sources: change an address there, never here) -->

<img src=".github/donate/btc.svg" width="192" align="left" alt="QR code of the address for Bitcoin">

<img src=".github/donate/icon-btc.svg" width="24" height="24" align="top" alt=""> **Bitcoin**<br><sub>BTC, on the Bitcoin network</sub>

A Taproot address (it starts with bc1p). A few older wallets and exchanges cannot send to Taproot addresses yet.

```text
bc1pmuuq249apm4zs83kmgj2f444xjzdzu6amlc8j056h4mvx9l7wekqy2wgv6
```

<br clear="left">

<img src=".github/donate/evm.svg" width="184" align="left" alt="QR code of the address for Ethereum and EVM networks">

<img src=".github/donate/icon-evm.svg" width="24" height="24" align="top" alt=""> **Ethereum and EVM networks**<br><sub>ETH, stablecoins and other tokens on Ethereum, Base, Arbitrum, Optimism, Polygon, BNB Chain and other EVM networks</sub>

The same address on every EVM-compatible network: use whichever has the lowest fee for you.

```text
0x2f46f5b575c4ae379b58d4471b37d2ed55397f6d
```

<br clear="left">

<img src=".github/donate/sol.svg" width="184" align="left" alt="QR code of the address for Solana">

<img src=".github/donate/icon-sol.svg" width="24" height="24" align="top" alt=""> **Solana**<br><sub>SOL and SPL tokens such as USDC, on Solana</sub>

No memo or tag is needed. Capital and small letters are different characters in a Solana address, so copy it rather than typing it.

```text
2pZjiHjADu2P9qwxc58pkvRWngGqBn7vE3d9gncu34XJ
```

<br clear="left">

<img src=".github/donate/xmr.svg" width="224" align="left" alt="QR code of the address for Monero">

<img src=".github/donate/icon-xmr.svg" width="24" height="24" align="top" alt=""> **Monero**<br><sub>XMR, on the Monero network</sub>

A subaddress (it starts with 8). No payment ID is needed.

```text
85pC3mUAFWnTjYzkEWLS3VQBZdq7FEKSbbLmeiouBnsr5PKqhuenfXPBsMYt8C6da4DnrTJ3RdjksC44zZRE6YpvJaq5fcn
```

<br clear="left">

<img src=".github/donate/zec.svg" width="272" align="left" alt="QR code of the address for Zcash">

<img src=".github/donate/icon-zec.svg" width="24" height="24" align="top" alt=""> **Zcash**<br><sub>ZEC, shielded, on the Zcash network</sub>

A unified address (it starts with u1) with shielded receivers only, and no transparent one. Send from a wallet that supports unified addresses; an exchange that can only withdraw to transparent t-addresses cannot send here.

```text
u146gwwuvfh97ufw4l329ry5ld0amxy740xjgj90wkx3qjkwc2yd6dysm6khfmk5m4mlrhkz65kmqnwxw74lytukpuqp4ymvtevsrf5fnt6uwlw4wjuvaj2saux70pjhzjhxz88z23940qgpgvzpuf0qxnehcv30y8pzu522laevjywy28
```

<br clear="left">

<!-- donate:end -->

Before you send:

- After scanning or pasting, compare the first and last six characters with the address shown here.
- Use the network named with the address. A transfer made on another network may never arrive.
- A transfer cannot be cancelled or reversed once it is sent, so check the address and the amount first.
- Bitcoin, EVM and Solana transfers are public: anyone can look up the amount and the sending address. Monero and shielded Zcash transfers do not show them.

## Acknowledgements

- [CodeWeavers](https://www.codeweavers.com/), for publishing the CrossOver sources, and the [Wine](https://www.winehq.org/) project.
- [3Shain/dxmt](https://github.com/3Shain/dxmt): Direct3D 10/11 on Metal, and the [LLVM](https://llvm.org/) project, whose libraries DXMT's shader converter uses.
- [athei](https://github.com/athei): [x87sidecar](https://github.com/athei/x87sidecar) and the two Wine patches that go with it.
- [Gcenx](https://github.com/Gcenx): the macports-wine ports, and the llvm-mingw fixes behind one of the Wine patches.
- [MacPorts](https://www.macports.org/) and [llvm-mingw](https://github.com/mstorsjo/llvm-mingw).

SSF Play is a project of [ssf.network](https://ssf.network).
