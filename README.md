<p align="center">
  <img src="assets/logo.png" width="128" alt="Neon VI logo">
</p>

<h1 align="center">Neon VI</h1>

<p align="center">
  A launcher and compatibility layer that runs an Xbox Series title natively on Windows,<br>
  from game files you supply.
</p>

<p align="center">
  <a href="https://github.com/Blazzer10200/neon-vi/releases/latest/download/NeonVI-win-Setup.exe"><b>Download for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Blazzer10200/neon-vi/releases">All releases</a>
  &nbsp;·&nbsp;
  <a href="CHANGELOG.md">What's new</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Blazzer10200/neon-vi/issues/new/choose">Report a bug</a>
</p>

> [!IMPORTANT]
> Neon VI contains no game files, code or assets. You need your own copy of the game.
> Neon VI is not affiliated with or endorsed by the game's developer or publisher.

## Contents

- [Highlights](#highlights)
- [Requirements](#requirements)
- [Install](#install)
- [First start](#first-start)
- [Updates](#updates)
- [Settings](#settings)
- [The Neon VI menu](#the-neon-vi-menu) and its [Trainer](#trainer)
- [Co-op](#co-op)
- [Keys](#keys)
- [Troubleshooting](#troubleshooting)
- [Reporting a bug](#reporting-a-bug)
- [Where your files are](#where-your-files-are)
- [Source, license and credits](#source-license-and-credits)

## Highlights

- **One window to start from.** Choose your game folder once, then press Play. The launcher checks
  the folder, shows the shader build's progress, and follows the game's log while it runs.
- **Updates inside the launcher.** A new release appears on the Play page with its notes and its
  size, downloads in the background, and installs on a restart.
- **Picture settings in one place.** Resolution, DLSS or FSR upscaling, frame generation and more,
  without editing a file.
- **Two console profiles.** Series S, recommended on every card: lighter textures, steadier performance. Series X is heavier: full textures and effects, and more card memory.
  The Play page compares the two for your card.
- **Controller play.** Xbox and PlayStation controllers work out of the box, and holding View
  (Create, Share) for a second opens the Neon VI menu over the game.
- **A trainer beside the game.** Story-mode cheats in plain words, locked behind a warning until you
  unlock them, with your saves copied first.
- **Streamer mode.** One switch hides your user name and game folder, keeps the overlay off the
  picture and holds a steady frame rate for a stream or a recording.
- **Bug reports in one click.** Send a report from the launcher or from the in-game menu and get
  a number to pass on; mark a moment while you play so the report shows exactly when.

## Requirements

| | |
| --- | --- |
| **System** | Windows, 64-bit |
| **Graphics card** | DirectX 12 Ultimate: hardware ray tracing and Shader Model 6.6. GTX 10-series and GTX 16-series cards are not supported. |
| **Memory** | Tested on a PC with 32 GB, where the game holds about 24 GB while playing. With little memory free the game stutters badly; restarting the PC or closing other programs before playing helps. 16 GB has not been tested. Windows' page file must be large enough: the Play page says when it is not, and its **Set** button fixes it. |
| **Game** | Your own unpacked game folder: `game_scarlett_master.exe` beside its `.rpf` archives, with `data\ttdb\graphics\ttdb_graphics.ttpf` present. Tested with game version 1.0.2.1. |
| **Controller** | Xbox or PlayStation. Keyboard and mouse do not control the game. |

## Install

1. Download [`NeonVI-win-Setup.exe`](https://github.com/Blazzer10200/neon-vi/releases/latest/download/NeonVI-win-Setup.exe)
   and run it.
2. The installer is not code-signed, so Windows SmartScreen asks once. Choose **More info**, then
   **Run anyway**.
3. Neon VI Launcher opens when the installer has finished.

Prefer no installer? [`NeonVI-win-Portable.zip`](https://github.com/Blazzer10200/neon-vi/releases/latest/download/NeonVI-win-Portable.zip)
is the same program as a folder: unzip it anywhere and start `Neon VI Launcher.exe`.

## First start

The launcher walks you through three steps:

1. **Find your game folder.** Choose the folder that holds `game_scarlett_master.exe`.
2. **Check your graphics card.** On an NVIDIA card, choose **Apply fix** (Windows asks for
   administrator rights). On a PC with two graphics chips, choose **Open graphics settings** and
   set Neon VI to **High performance**.
3. **Pick a console profile.** Series S is recommended on every card; Series X is heavier.

Then press **Play**. The launcher sets the picture for your screen and graphics card; you can
change it under Settings, Picture.

The first start builds shaders, about 20 minutes in two parts:

- About 10 minutes before the menu. The controller is held until this part is done, so leave the
  game at its menu until the launcher says it has finished.
- About 10 more minutes on the loading screen when you start the game for the first time. The bar
  at the top of the picture shows the progress.

Later starts skip the build. It runs again after a new graphics driver, and after an update only
when the release notes say so.

## Updates

The launcher looks for a new release by itself and shows it on the Play page. **Download** fetches
it in the background, and **Restart now** installs it.

- An update is never installed while the game is running.
- Your settings, saves, shader cache and logs are kept.
- When an update changes how the shaders are made, **Play** first asks you to rebuild them: the game
  opens, builds them and closes by itself, once.

## Settings

| Tab | What it holds |
| --- | --- |
| **General** | Window mode (borderless or windowed), frame pacing, texture memory budget and shader warm-up. Window mode and the texture budget are the same settings as in the Neon VI menu in the game (F10): a change in either shows in the other. Streamer mode and its three parts: hide personal info, clean picture, steady frames (30 a second, 60 on screen with frame generation 2x); in the game the same switches are in the Neon VI menu, Game tab, and while the clean picture is on, `F9` shows nothing. |
| **Picture** | **Automatic** picks the resolution, upscaler (DLSS or FSR), its mode and frame generation for your graphics card and screen before every start, and says why; **Sharper** and **Smoother** move one step either way. Change one of those yourself, here or in F10, and the picture is yours (**Manual**). Language, frame-rate cap, sharpening, NVIDIA Reflex, texture detail, motion blur and exposure are on the same tab. |
| **Overlay** | The performance panel: show it at start or only with `F9`; FPS only, Essentials or Expanded; which readings it shows; Corner, Split or Strip layout and its corner; size, text size, background and colour. The same settings are in the Neon VI menu, Overlay tab. |
| **Controller** | How to open the Neon VI menu in the game on your controller, what each button does in it, and the DualSense trigger switch. |
| **Storage** | What the shader cache holds on disk. **Rebuild** builds the shaders again in one run that closes by itself, for glitches or new stutter. **Reset** clears the cache, so the next start is a first start. Logs, save backups and the launcher's update package, with their sizes. |

To remove Neon VI, use **Uninstall** on the About page. It removes the program with its settings,
saves, shader cache and logs. In your game folder it leaves the `shvi` folder the trainer uses;
delete that folder by hand if you want it gone.

## The Neon VI menu

Hold View (Create on PS5, Share on PS4, Back on other controllers) for one second to open the
Neon VI menu over the game; a bar at the bottom fills while you hold. Holding it again, or B (○), closes it.
A short press still opens the game's map. While the menu is open the game gets no buttons.
Holding View + Menu (Create + Options, Share + Options, Back + Start) or LB + RB + View works too,
and on PlayStation pressing the touchpad counts as Share or Create.

The menu is a panel at the left with the game live beside it, and the world waits while it is open
(Menu tab: paused, slowed or running; never during multiplayer). The D-pad or left stick moves, LB and
RB (L1 and R1) switch tabs, and A (✕) changes a row: it flips a row of two values and opens the list
of a longer one. Left and right never change a row, so a brushed D-pad changes nothing.
X (□) puts a row back to what it was when you opened the menu; Y (△) shows its old value until your
next press. Each tab counts what you changed, and closing the menu after a change lists every
change first: keep them all, or undo one or all. The menu clicks softly as you move (Menu tab:
soft, full or off).

The tabs: Picture (resolution, upscaler, frame generation, Reflex, frame-rate cap), Display (window,
sync, colour, blur, HUD), Graphics (the game's own options in seven groups), Performance, Overlay,
Controller, Game, Report and Menu. The launcher's
Settings, Controller tab, shows the buttons too.

### Trainer

Tap View twice quickly, once you are in the world, to open the trainer's own
menu beside the game at the right. It drives the trainer of [ScriptHook VI](https://github.com/modpapi/scripthook-vi)
in story mode: player, weapons, vehicle, spawning, teleport, time, weather and world. It starts
locked behind a warning, because what it changes can stay in your saves and some rows can break
a mission or crash the game. Holding A (✕) for two seconds on the warning copies your saves to
`data\7952987A\trainer-backups\` (the newest five copies are kept) and unlocks it; the warning shows once, and later starts copy your saves
the same way before the trainer opens. It opens on your Favorites (Y adds or removes one, X moves it up); LB and RB go through
its pages, and B closes it. Rows that cannot be undone ask for a second press. The Game tab's
**Trainer shortcut** row switches the shortcut off.

To run it, Neon VI puts a `shvi` folder in your game folder at each start: the trainer plugin, its
table of the game's functions, and two switches.

## Co-op

Play one world with up to three friends, each on their own PC with their own copy of the game. The
PCs find each other through [Tailscale](https://tailscale.com) (free): install it on every PC and
sign in to one tailnet. On the launcher's **Co-op** page, one player chooses **Host** and sends
the invite from that page; each friend chooses **Join** and picks the host's PC from their tailnet
(or types the address from the invite). Then everyone presses **Play**: the session starts once
you are in the world.

- Shared: the players themselves, their cars, the clock and the weather (the host's).
- Not yet: shooting and melee between players.
- **Ghost test** draws your own movement two seconds late as a second player, to see that co-op
  works on your PC without a friend.

## Keys

The game itself is played with the controller. These keys belong to Neon VI:

| Key | What it does |
| --- | --- |
| `F10` | Opens the same Neon VI menu, for when a keyboard is at hand. |
| `F9` | Shows or hides the performance panel (its detail and layout: Settings > Overlay, or F10 > Overlay). |
| `Alt+Enter` | Switches between borderless and windowed. |

## Troubleshooting

The launcher's error screen shows the exit code.

| What you see | Cause and fix |
| --- | --- |
| Exit code `78`, right at the start | The graphics card has no DirectX ray tracing. Neon VI cannot run on it. |
| Exit code `-2005270523`, after the loading screen | The graphics card stopped answering. On NVIDIA, apply the graphics card fix from setup. On an 8 to 12 GB card, choose the Series S profile and set the texture memory budget to 2500 MB in Settings. |
| Exit code `-1073740791` | The wrong graphics chip is in use, or the card ran out of memory. Set Neon VI to **High performance** in the Windows graphics settings, choose the Series S profile, and set the texture memory budget to 2500 MB. |
| Exit code `-2147483645`, after the title screen | A game file is missing. Check that `data\ttdb\graphics\ttdb_graphics.ttpf` (34,411,776 bytes) exists in your game folder. |
| Exit code `-2147483645`, right at the start | The resolution is not one the game accepts. Choose one from the list under Settings, Picture. |
| The controller does nothing at the start | Wait for the shader build to finish. If it still does nothing, close Steam and DS4Windows so they do not take the controller. |

Something else? See [Reporting a bug](#reporting-a-bug).

## Reporting a bug

- **While you play**: hold View and d-pad down for 1.5 seconds (menu closed) the moment something
  goes wrong; that marks it in the log. To send, open the Neon VI menu's **Report** tab, pick what
  went wrong and choose **Send**. The launcher must be running.
- **From the launcher**: **Logs**, then **Send a report**, pick what went wrong and choose **Send**.
  After a crash the error screen offers the same.

You get a number like `NV-AB12CD`: pass it on with what you did and saw. A report holds the logs of
your last three starts, your Neon VI settings, and a short summary of your PC (Windows version,
processor, graphics card and driver, memory and page file, monitors, and whether programs such as
OBS or Discord were running). Your Windows user name is taken out. It goes only to the Neon VI
team, and nothing is sent until you choose Send, unless you allowed **Send crash reports
automatically** (Play asks once; off until you allow it; Settings, General changes it): then a game
that ends abnormally, not by your pressing Stop, sends one by itself, at most one every 10 minutes
and five a day.

Without a connection: **Logs**, then **Export logs** makes the same zip;
[open an issue](https://github.com/Blazzer10200/neon-vi/issues/new/choose) and attach it.

## Where your files are

Setup installs Neon VI for your Windows user. **Logs**, then **Open logs folder**, takes
you to the `logs` folder inside the install folder. Next to it:

| Folder or file | What it is |
| --- | --- |
| `current\` | The program. Every update replaces it. |
| `data\` | Your picture settings and saves. |
| `cache\` | The built shaders. Deleting it makes the next start build them again. |
| `logs\` | The logs of the last three starts, `health.csv` of the last start, and reports you made. |
| `options.ini`, `game-dir.txt` | The launcher's options and the path of your game folder. |
| `report-id.txt` | A random number that ties your reports together. |
| `auto-reports.txt` | The times of automatic crash reports, kept 24 hours for their limit. |

## Source, license and credits

The Neon VI layer (`bin\neonvi.exe`) is free software under **GPL-3.0-or-later**. Every release
carries the exact source it was built from, as `NeonVI-<version>-layer-source.zip`.

The layer is a modified version of [larp](https://git.larpcity.xyz/larpcity/larp) by gamingwithhomie and
contributors. larp builds on VIctory by Marvisak and
contributors, and on [Darner](https://github.com/tyr0nsur/Darner) and its contributors.

The trainer is [ScriptHook VI](https://github.com/modpapi/scripthook-vi) by its contributors
(GPL-3.0-or-later), with Neon VI's bridge to the menu. Every release carries the source of the
ScriptHook VI commit it ships, as `NeonVI-<version>-scripthook-source.zip`.

[NOTICE.md](NOTICE.md) lists everything a release contains, with its owner and license.
