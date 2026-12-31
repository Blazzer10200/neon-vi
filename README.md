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
- [Mouse and keyboard](#mouse-and-keyboard)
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
- **Two console profiles.** Series S: lighter textures, steadier performance. Series X, recommended on RTX 40 and 50 cards with 16 GB or more: full textures and effects, and more card memory.
  The Play page compares the two for your card.
- **Controller, or mouse and keyboard.** Xbox and PlayStation controllers work out of the box, and
  so do mouse and keyboard. Holding View (Create, Share) on a controller for a second, or pressing
  `F10`, opens the Neon VI menu over the game.
- **A trainer beside the game.** Story-mode cheats in plain words, with your saves copied first.
- **A library of your own.** Your save copies, mods, trophies and Photo Mode pictures on one page.
- **Eleven languages.** The launcher follows the language you choose in the Neon VI menu.
- **Streamer mode.** One switch hides your user name and game folder, keeps the overlay off the
  picture and holds a steady frame rate for a stream or a recording.
- **Bug reports in one click.** Send a report from the launcher or from the in-game menu and get
  a number to pass on; mark a moment while you play so the report shows exactly when.

## Requirements

| | |
| --- | --- |
| **System** | Windows, 64-bit |
| **Graphics card** | DirectX 12 Ultimate: hardware ray tracing, mesh shaders and Shader Model 6.6. GTX 10-series cards, some GTX 16-series cards and the Radeon RX 5000 series and older are not supported. |
| **Memory** | Tested on a PC with 32 GB, where the game holds about 24 GB while playing. With little memory free the game stutters badly; restarting the PC or closing other programs before playing helps. 16 GB has not been tested. Windows' page file must be large enough: the Play page says when it is not, and its **Set page file** button fixes it. |
| **Game** | Your own unpacked game folder: `game_scarlett_master.exe` beside its `.rpf` archives, with `data\ttdb\graphics\ttdb_graphics.ttpf` present. Tested with game version 1.0.2.1. |
| **Controls** | An Xbox or PlayStation controller, or mouse and keyboard. |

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
   set `bin\neonvi.exe` in the launcher's folder (installed:
   `%LOCALAPPDATA%\NeonVI\current\bin\neonvi.exe`) to **High performance**.
3. **Pick a console profile.** Setup marks the one recommended for your card.

Then press **Play**. The launcher sets the picture for your screen and graphics card; you can
change it under Settings, Picture.

The first start builds shaders, about 20 minutes in two parts:

- About 10 minutes before the menu. The controller is held until this part is done, so leave the
  game at its menu until the launcher says it has finished.
- About 10 more minutes on the loading screen when you start the game for the first time. A card
  at the top of the picture shows the progress.

Later starts skip the build. It runs again after a new graphics driver, and after an update only
when the release notes say so.

## Updates

The launcher looks for a new release by itself and shows it on the Play page. **Download** fetches
it in the background, and **Restart and update** installs it.

- An update is never installed while the game is running.
- Your settings, saves, shader cache and logs are kept.
- Update only from inside the launcher. Do not run a newer Setup over an installed copy: Setup can
  replace the whole folder, with your settings, shader cache and saves in it. The launcher puts the
  saves back from its own copies ([Where your files are](#where-your-files-are)).
- When an update needs a long rebuild of the shaders, **Play** first asks you to do it: the game
  opens, builds them and closes by itself, once.

## Settings

| Tab | What it holds |
| --- | --- |
| **General** | Window mode (borderless or windowed), frame pacing, texture memory budget and shader warm-up. Window mode and the texture budget are the same settings as in the Neon VI menu in the game (F10): a change in either shows in the other. Streamer mode and its three parts: hide personal info, clean picture, steady frames (30 a second, 60 on screen with frame generation 2x); whether the FPS panel shows at the start; and **Export** and **Import**, one file with every setting of the F10 menu. In the game the same switches are in the Neon VI menu, Tools tab, and while the clean picture is on, `F9` shows nothing. |
| **Picture** | **Automatic** picks the resolution, upscaler (DLSS or FSR), its mode and frame generation for your graphics card and screen before every start, and says why; **Sharper** and **Smoother** move one step either way. Change one of those yourself, here or in F10, and the picture is yours (**Manual**). Language, frame-rate cap, sharpening, NVIDIA Reflex, HDR, texture detail, motion blur and exposure are on the same tab. **DLSS 5** (experimental, RTX cards with driver 610.88 or newer, off by default) is a 745 MB download you start there; Automatic never turns it on, and on RTX 40 it pauses while frame generation is above 2x. |
| **Controls** | **Play with**: Automatic (whichever you use), Controller or Mouse and keyboard; the same choice as in the Neon VI menu, Controls tab. Every key, to change with a press, and the DualSense trigger switch. |
| **Storage** | What the shader cache holds on disk. **Rebuild** builds the shaders again in one run that closes by itself, for glitches or new stutter. **Reset** clears the cache, so the next start is a first start. Logs and the launcher's update package, with their sizes. |

**Search** beside the tabs finds a setting on any of them. What the FPS panel shows and how it looks is set in
the game: Neon VI menu, Overlay tab.

To remove Neon VI, use **Uninstall** on the About page. It removes the program with its settings,
saves, shader cache and logs; a copy of the saves goes to `Documents\Neon VI saves` first. The launcher's own
copies in `%LOCALAPPDATA%\NeonVI Save Copies` stay as well, and a new install puts the newest back;
delete that folder if you want to start over. In your
game folder it leaves the `shvi` folder the trainer uses; delete that folder by hand if you want
it gone.

## The Neon VI menu

Hold View (Create on PS5, Share on PS4, Back on other controllers) for one second to open the
Neon VI menu over the game; a pill at the bottom of the screen fills while you hold. Holding it again, or B (○), closes it.
A short press still opens the game's map. While the menu is open the game gets no buttons.
Holding View + Menu (Create + Options, Share + Options, Back + Start) or LB + RB + View works too,
and on PlayStation pressing the touchpad counts as Share or Create.

The menu is a panel at the left with the game live beside it, and the world waits while it is open
(Overlay tab, World while open: paused, slowed or running; in a game ZexM started it always runs). The D-pad or left stick moves, LB and
RB (L1 and R1) switch tabs, and A (✕) opens the row's list, even one of two values. Left and right
never change a row, so a brushed D-pad changes nothing.
X (□) puts a row back to what it was when you opened the menu; Y (△) shows its old value until your
next press. Each tab counts what you changed, and closing the menu after a change lists every
change first: keep them all, or undo one or all. The menu clicks softly as you move (Overlay
tab, Menu sounds: soft, full or off).

The tabs: Picture (quick setup, upscaler, textures, blur, colour; the game's own options under Engine
settings), Smoothness (frame generation, Reflex, frame-rate cap, draw distance, city life), Screen
(resolution, window, HDR, radar, field of view, first person), Controls, Overlay (the FPS panel and this menu) and
Tools (trainer, streamer mode, reports, language, saving and loading your settings).

### Trainer

Tap View twice quickly, or press `F2`, once you are in the world, to open the trainer's own
menu beside the game at the right. It drives the trainer of ScriptHook VI
in story mode: player, weapons, vehicle, spawning, teleport, time, weather and world. What it
changes can stay in your saves and some rows can break a mission or crash the game, so the first
time it opens in a session it copies your saves to `data\7952987A\trainer-backups\` (the newest
five copies are kept) before any row works; if the copy fails, it stays closed and says so. It opens on your Favorites (Y adds or removes one, X moves it up); LB and RB go through
its pages, and B closes it. Rows that cannot be undone ask for a second press. The Tools tab's
**Trainer** row switches the shortcut off.

To run it, Neon VI puts a `shvi` folder in your game folder at each start: the trainer plugin, its
table of the game's functions, and two switches.

## Mouse and keyboard

These are the default keys. Change them in the launcher under Settings, Controls, or in the game under the Neon VI menu (`F10`), Controls.

| Action | Default |
| --- | --- |
| Move | `W` `A` `S` `D`; hold `G` to walk |
| Look | Mouse |
| Shoot, aim | Left button, right button |
| Reload | `R` |
| Run | `Shift` |
| Jump or climb, handbrake | `Space` |
| Crouch | `Ctrl` |
| Melee | `B` |
| Interact, get in or out of a vehicle | `F` or `E` |
| Weapon wheel | `Tab` |
| Scroll the phone's lists | Mouse wheel |
| Cover | `Q` or middle button |
| Headlights, horn | `H`, `G` |
| Focus | `Caps Lock` |
| Look behind | `C` |
| Map (View) | `V` or `M` |
| D-pad | Arrow keys, or `1` to `4` |
| Pause menu | `Esc` or `P` |
| Right stick with the mouse | Hold `Alt` |
| Locks and puzzles | Mouse; if it does not respond, hold `Mouse 4` or `Mouse 5` too |

## Keys

These keys belong to Neon VI (the launcher lists them too, under Settings, Controls, Shortcuts):

| Key | What it does |
| --- | --- |
| `F10` | Opens the same Neon VI menu from the keyboard. |
| `F9` | Shows or hides the FPS panel (what it shows and where: F10 > Overlay). |
| `Alt+Enter` | Switches between borderless and windowed. |
| `F2` | Opens or closes the trainer. Story mode only. |
| `F6` | Lets the mouse go, or takes it again. `F10` and `Alt+Tab` free it too. |
| `F5` | Keeps the on-foot keys while you are in a vehicle. |
| `F8` | Changes how the car camera swings back. In ZexM it opens ZexM's console instead. |
| `F11` | Makes the keys for the triggers press gradually, for the safe drill. Press it again, or walk forward for a second, to end it. |
| `[` `]` | Mouse speed down and up. |

`F5`, `F6`, `F8`, `F11`, `[` and `]` work while you play with mouse and keyboard.

## Troubleshooting

The launcher's error screen shows the exit code.

| What you see | Cause and fix |
| --- | --- |
| Exit code `78`, right at the start | The graphics card has no DirectX ray tracing or mesh shaders. Neon VI cannot run on it. |
| Exit code `-2005270523`, after the loading screen | The graphics card stopped answering. On NVIDIA, apply the graphics card fix from setup. On an 8 to 12 GB card, choose the Series S profile and set the texture memory budget to 2500 MB in Settings. |
| Exit code `79`, right at the start | The graphics driver could not start DirectX 12. Update the graphics driver. |
| Exit code `-1073740791` | The game stopped itself, and the code alone does not say why: send a report from the launcher, or export the logs. On a PC with two graphics chips the wrong one may be in use: set `bin\neonvi.exe` in the launcher's folder (installed: `%LOCALAPPDATA%\NeonVI\current\bin\neonvi.exe`) to **High performance** in the Windows graphics settings, and if it still happens, choose the Series S profile and set the texture memory budget to 2500 MB. |
| Exit code `-2147483645`, after the title screen | A game file is missing. Check that `data\ttdb\graphics\ttdb_graphics.ttpf` (34,411,776 bytes) exists in your game folder. |
| Exit code `-2147483645`, right at the start | The resolution is not one the game accepts. Choose one from the list under Settings, Picture. |
| The controller does nothing at the start | Wait for the shader build to finish. If it still does nothing, close Steam and DS4Windows so they do not take the controller. |

Something else? See [Reporting a bug](#reporting-a-bug).

## Reporting a bug

- **While you play**: hold View and d-pad down for 1.5 seconds (menu closed) the moment something
  goes wrong; that marks it in the log. To send, open the Neon VI menu's **Tools** tab, pick what
  went wrong and send it. The launcher must be running.
- **From the launcher**: **Logs**, then **Send a report**, pick what went wrong and choose **Send**.
  After a crash the error screen offers the same.

You get a number like `NV-AB12CD`: pass it on with what you did and saw. A report holds the logs of
your last three starts, your Neon VI settings, and a short summary of your PC (Windows version,
processor, graphics card and driver, memory and page file, monitors, and whether programs such as
OBS or Discord were running). Your Windows user name is taken out. It goes only to the Neon VI
team, and nothing is sent until you choose Send, unless you allowed **Send reports automatically**
(Play asks until you allow it or tick Don't ask again; Settings, General changes it). Then a crash
sends one by itself, at most one every 10 minutes and five a day, and so does a session that ran
badly (a low frame rate, many long freezes or too little card memory), at most one a day. Settings
can keep it to crashes only.

Without a connection: **Logs**, then **Export logs** makes the same zip;
[open an issue](https://github.com/Blazzer10200/neon-vi/issues/new/choose) and attach it.

## Where your files are

Setup installs Neon VI for your Windows user. **Logs**, then **Open folder**, takes
you to the `logs` folder inside the install folder. Next to it:

| Folder or file | What it is |
| --- | --- |
| `current\` | The program, with the layer in `bin\` and the trainer in `shvi\`. Every update replaces it. |
| `data\` | Your picture settings and saves. |
| `cache\` | The built shaders. Deleting it makes the next start build them again. |
| `dlss-nr\` | DLSS 5's file, only if you installed it. Remove it in Settings, Storage. |
| `logs\` | The logs of the last three starts, `health.csv` of the last start, and reports you made. |
| `options.ini`, `game-dir.txt` | The launcher's options and the path of your game folder. |
| `report-id.txt` | A random number that ties your reports together. |
| `%LOCALAPPDATA%\NeonVI Save Copies\` | Copies of your saves, outside the install folder: the newest five and the last one of each of the last 14 days you played. Not made by the portable version. |
| `auto-reports.txt` | The times of automatic reports, kept 24 hours for their limits. |

## Source, license and credits

The Neon VI layer (`bin\neonvi.exe`) is free software under **GPL-3.0-or-later**. Every release
carries the exact source it was built from, as `NeonVI-<version>-layer-source.zip`.

The layer is a modified version of [larp](https://git.larpcity.xyz/larpcity/larp) by gamingwithhomie and
contributors. larp builds on VIctory by Marvisak and
contributors, and on [Darner](https://github.com/tyr0nsur/Darner) and its contributors.

The trainer is ScriptHook VI by its contributors (GPL-3.0-or-later; its repository,
`github.com/modpapi/scripthook-vi`, went offline in December 2026), with Neon VI's bridge to the
menu. Its Add cash, Super jump, Vehicle jump and Auto Drive rows follow [Kerosene](https://github.com/ACDevkit/Kerosene) (MIT). Every release carries the source of the
ScriptHook VI commit it ships, as `NeonVI-<version>-scripthook-source.zip`.

Multiplayer is [ZexM](https://getzexm.com) or [FasterMP](https://fastermp.app), launchers of their
own by other teams. The Multiplayer page takes you to their downloads, and opens ZexM once it is
installed; no part of either comes with Neon VI. Start the game once from Neon VI first. When ZexM
asks which program starts your game, or under Settings, Choose file in FasterMP, pick
`%LOCALAPPDATA%\NeonVI\current\bin\neonvi.exe` (the page's Copy its path button has it). In FasterMP,
Change game then takes `game_scarlett_master.exe` in your game folder; the page copies that path too. The game then runs without
the trainer and your own mods. Do not cheat there.

[NOTICE.md](NOTICE.md) lists everything a release contains, with its owner and license.
