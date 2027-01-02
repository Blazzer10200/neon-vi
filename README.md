<p align="center">
  <img src="assets/logo.png" width="128" alt="Neon VI logo">
</p>

<h1 align="center">Neon VI</h1>

<p align="center">
  A launcher that runs an Xbox Series title natively on Windows,<br>
  from game files you supply.
</p>

<p align="center">
  The game runs on the Native engine of <b>Tequila, by recompdev</b>.<br>
  Neon VI adds its launcher, its <code>F10</code> menu, its <code>F2</code> trainer and fixes on top.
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
> Neon VI is not made or endorsed by the game's developer or publisher, or by the Tequila team.

## Contents

- [Highlights](#highlights)
- [Requirements](#requirements)
- [Install](#install)
- [First start](#first-start)
- [Updates](#updates)
- [Settings](#settings)
- [Menus over the game](#menus-over-the-game)
- [Streaming](#streaming)
- [Mouse and keyboard](#mouse-and-keyboard)
- [Keys](#keys)
- [Troubleshooting](#troubleshooting)
- [Reporting a bug](#reporting-a-bug)
- [Where your files are](#where-your-files-are)
- [Source, license and credits](#source-license-and-credits)

## Highlights

- **One window to start from.** Choose your game folder once, then press Play.
- **Updates inside the launcher**, with their notes and size.
- **Settings that fit your PC.** Automatic picks them by your graphics card and learns as you play.
- **Menus over the game**: settings on `F10`, a trainer on `F2`, an FPS display on `F9`.
- **Streamer mode** that keeps those menus off your stream.
- **Controller, or mouse and keyboard.** Xbox and PlayStation controllers are supported.
- **A library** with your save copies, trophies and photos. Played on Xbox? It brings your story saves
  over from the Xbox cloud (beta).
- **Bug reports from the launcher**, with a number to pass on.

## Requirements

| | |
| --- | --- |
| **System** | Windows, 64-bit. Before Windows 11 version 24H2, Developer Mode must be turned on. |
| **Graphics card** | NVIDIA RTX 30, AMD Radeon RX 6000, Intel Arc or newer, with **Resizable BAR** turned on in the PC's BIOS. GTX cards, RTX 20 and Radeon RX 5000 and older cannot run the game. |
| **Tested** | RTX 4070 Ti SUPER, with mouse and keyboard. AMD cards, Intel cards and 8 GB cards are not tested yet. |
| **Disk** | About 10 GB free for the first start, on the drive Neon VI is on (Windows' own; for the portable version the one you unzipped it to), also when the game is on another. It grows as you play: the prepared textures may take up to 60 GB. |
| **Memory** | Tested with 32 GB. Windows' page file must be large enough: the Play page says when it is not, and **Set page file** fixes it. |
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
   administrator rights). On a PC with two graphics chips there is nothing to set: Neon VI picks the
   stronger one. Should the game ever run on the weaker one, add `tequila.exe` from
   `%LOCALAPPDATA%\NeonVI\native\app\native\` to Windows' graphics settings and choose **High performance**.
3. **Pick a console profile.** Setup marks the one recommended for your card.

Then press **Play**. If your PC cannot run the game, a page says why and what to do.

The first start prepares your own copy of the game once. It takes 5 to 30 minutes, by PC; the Play page
shows how far it is, and the game starts by itself. While it fits the game to your graphics card
you can press **Play now**, but the game stutters at first. Later starts are short. The preparation
runs again after a new graphics driver or a game update.

## Updates

The launcher looks for a new release by itself and shows it on the Play page. **Download** fetches
it, and **Restart and update** installs it.

- An update is never installed while the game is running.
- Your settings, saves, shader cache and logs are kept.
- Update only from inside the launcher. Do not run a newer Setup over an installed copy: Setup
  empties the folder. The launcher then puts the saves back from its own copies
  ([Where your files are](#where-your-files-are)).

### Coming from version 3

Version 4.0.0 has a new engine. Read this before you update.

- Your card needs Resizable BAR ([Requirements](#requirements)).
- Saves, trophies and choices such as language, HDR and controls are copied over once. The old ones
  stay where they are.
- The picture is set up fresh. **Use my old settings** on the Play page brings yours back.
- Your own mods are not loaded yet.
- Keys you changed are not carried over. Set them again in [F10](#f10), Controls.
- The `shvi` folder that version 3 put in your game folder is not used. You can delete it.

### Coming from Xbox

Since 4.0.2 (beta) the launcher can bring your story saves over from an Xbox Series X or S:

1. On the Xbox, save, quit the game and wait a minute, so the save reaches the Xbox cloud.
2. On this PC, start the game once if you never have, and sign in to the Xbox app with the same account.
3. In the launcher, open Library, Saves, **Import saves**, **My Xbox** and press **Find my saves**.
4. Pick your saves and press **Import**. In the game, load them from Load Game.

Each save goes into the slot it has on the console. The launcher says when it replaces a save on this
PC, and copies yours first. It only reads from Xbox, and never sees your password. Microsoft does not
support this way officially, so it may stop working.

## Settings

| Tab | What it holds |
| --- | --- |
| **General** | Display mode (borderless or windowed), whether reports are sent automatically, **Show FPS at start**, and **Streamer mode** ([Streaming](#streaming)). |
| **Picture** | **Automatic** picks the picture settings for your graphics card and screen before every start; **Sharper** and **Smoother** move one step either way. Change one of them yourself and the picture is yours (**Manual**). Also here: language, resolution, FPS limit, upscaler (DLSS, FSR or XeSS), frame generation, NVIDIA Reflex, HDR, trees, textures, lighting, motion blur, heat haze, yellow tint and field of view. |
| **Controls** | **Play with**: Automatic, Controller or Mouse and keyboard. **DualSense adaptive triggers**. Keys are changed in the F10 menu. |
| **Storage** | **Prepare the game again**, for a broken picture or new stutter. **Start from zero** clears the cache, so the next start is like the first. Also logs and reports, and **Export** and **Import** of the game's settings as one file. |

**Search** finds a setting on any tab. The launcher comes in eleven languages, with some newer texts
in English only.

To remove Neon VI, use **Uninstall** on the About page. It removes the program with its settings,
saves, shader cache and logs, and first copies the saves to `Documents\Neon VI saves`. The copies in
`%LOCALAPPDATA%\NeonVI Save Copies` and `%LOCALAPPDATA%\NeonVI Native Save Copies` stay, and a new
install puts the newest back. Delete those two folders to start over. A portable copy is removed by
deleting its folder.

## Menus over the game

### F10

Press `F10` to open Neon VI's menu over the game. First you see the settings you change most, in one
row: overall look, frame generation, HDR, motion blur, field of view, FPS display and volume. Left
and right pick one, `Enter` opens its choices. `Tab` opens all settings.

What you pick waits in orange. **Apply** makes all of it count at once: the button, `Ctrl+Enter`, or
Menu (Options) on a controller. Closing with something waiting asks once.

The tabs are **Picture**, **Smoothness**, **Screen**, **Controls**, **Sound**, **FPS display**,
**Streaming** and **Tools** (skip the intro, screenshot folder, Exit game, credits).

| In the menu | Keyboard | Controller |
| --- | --- | --- |
| Switch tabs, or jump on a long page | `Q`, `E` | LB, RB (L1, R1) |
| Open a setting, or turn a switch over | `Enter` | A (✕) |
| Pick a choice, or go back | `Enter`, `Esc` | A, B (✕, ○) |
| See it in the game before you pick | hold `V` | hold X (□) |
| Apply | `Ctrl+Enter` | Menu (Options) |
| Default | `Del` | X (□) |
| Find a setting | just type its name | |
| Back to the one row | `Tab` | Y (△) |
| Back or close | `Esc` | B (○) |

The mouse works too. Some settings count only after a restart, and the menu says so. The small bars
show what a choice asks of your graphics card, processor and card memory. Most are estimates.

On a controller, hold **View** (**Create** on PlayStation) for a second. You can choose more buttons in
F10 under **Controls**, **Keys and buttons**.

### F2

`F2` opens the trainer: cheats, vehicles, weapons, teleports, weather and time. On a controller, tap
**View** (**Create**) twice. It opens on your favorites: star a row with `F` (Y, △) to put it there.
`Q` and `E` (LB, RB) turn the page, and `Del` (X, □) turns everything off.

Some rows change your save, such as the criminal profiles and cash. Copy your saves first. The trainer
is not there on multiplayer servers.

### F9

`F9` goes from the FPS alone to a short list (real frames, graphics card, processor, card memory), then
off. F10, **FPS display** has the corner, the size and what the list shows.

## Streaming

Turn on **Streamer mode** in the launcher (Settings, General) or in F10, **Streaming**. Then:

- Viewers do not see Neon VI's menus, the trainer or its messages. You still see the menus.
- Messages such as warnings and trophies do not come up. F10 can show them to you alone.
- The FPS display stays on the stream. F10 can hide it from viewers.
- The launcher's pages hide your Windows name and shorten folder paths.

It does not cover other programs: turn on Do not disturb in Windows for their notifications.

## Mouse and keyboard

These are the default keys. Change them in the game: `F10`, Controls, Keys and buttons.

| Action | Default |
| --- | --- |
| Move, look | `W` `A` `S` `D`, mouse |
| Shoot, aim | Left button, right button |
| Reload or back, run | `R` or `Backspace`, `Shift` |
| Jump, climb or melee; handbrake | `Space` or `X`; `Space` |
| Crouch | `Ctrl` |
| Get in or out of a vehicle, interact | `F`, `E` |
| Weapon wheel, next weapon | `Tab`, mouse wheel |
| Cover | `Q` or `Mouse 5` |
| Look behind | `C` or middle button |
| Focus | `Caps Lock` or `Mouse 4` |
| Switch shoulder while aiming | `X` |
| Quick throw or detonate, landing gear | `G` |
| Headlights, horn | `H`, `N` |
| Aircraft: turn, nose down and up | `Q` `E`, `Shift` `Ctrl` |
| Map, phone and D-pad | `V`, arrow keys |
| Pause menu | `Esc` |
| Right stick with the mouse, for locks and puzzles | Hold `Alt` |

## Keys

| Key | What it does |
| --- | --- |
| `F10` | Opens or closes the settings. |
| `F2` | Opens or closes the trainer. |
| `F9` | Changes the FPS display. |
| `F7` | First or third person. On a PlayStation controller: hold Create and click the touchpad. |
| `Alt+Enter` | Switches between borderless and windowed. |
| `F11` | Dismisses a warning on screen. |
| `F12` | Takes a screenshot. |
| `F3` | Turns DLSS 5 on or off, once it is installed. |
| `F6` | Lets the mouse go, or takes it again. |
| `F5` | Keeps the on-foot keys while you are in a vehicle. Press it again for the driving keys. |
| `F8` | Changes how the car camera swings back. |
| `[` `]` | Mouse speed down and up. |

`F5`, `F6`, `F8`, `[` and `]` work while you play with mouse and keyboard.

## Troubleshooting

Before you play, the launcher may show one of these:

| What it says | What to do |
| --- | --- |
| Resizable BAR is off | Open the BIOS, turn on **Resizable BAR** and **Above 4G Decoding**, turn off CSM, save and restart. If Windows then does not start, turn CSM back on. No such setting: update the BIOS. An RTX 30 card may also need NVIDIA's firmware update. |
| Windows needs one extra setting | Turn on Developer Mode, or update to Windows 11 version 24H2. |
| This card can't run the game | The card is too old. No setting changes that. |
| The game engine is missing or did not start | Your antivirus may have removed or blocked it. Allow the launcher's folder there, then use **Verify files** and **Repair** on the About page. |

After a crash, the error screen shows the exit code.

| What you see | Cause and fix |
| --- | --- |
| Exit code `-2005270523` | The graphics card stopped responding. Turn off Frame generation in Settings, Picture. On AMD and Intel, update the graphics driver. |
| Exit code `-1073740791` | The game stopped itself, and the code does not say why. Send a report. |
| Exit code `-2147483645` | A game file is missing, or the game does not accept the resolution. Check that `data\ttdb\graphics\ttdb_graphics.ttpf` (34,411,776 bytes) is in your game folder, or pick a resolution from the list under Settings, Picture. |
| Exit code `3` | The engine could not start the game. Use **Prepare the game again** in Settings, Storage. |

| While you play | What to do |
| --- | --- |
| The controller does nothing or acts twice | Close programs that remap it, such as DS4Windows. Connect it before you start the game. |
| The keys do the wrong thing in a vehicle | Press `F5`. |
| The mouse does not turn the camera | Click in the game. If the camera still stays, press `F6`. |
| The game runs slowly | Settings, Picture: choose **Smoother**. Series S also needs less from the card. |

Something else? See [Reporting a bug](#reporting-a-bug).

## Reporting a bug

Open **Logs**, then **Send a report**, pick what went wrong and press **Send report**. After a crash
the error screen offers the same. You get a number like `NV-AB12CD`: pass it on with what you did
and saw.

A report holds the logs of your last three starts, your settings and a short sheet of your PC
(Windows version and settings, processor, graphics card and driver, memory, screens, and which
overlay, recording, wallpaper, controller or browser programs are open). Your Windows user name is
taken out. It goes only to the Neon VI team.

Nothing is sent until you press **Send report**, unless you allowed automatic reports. Play asks
about them, and Settings, General changes it. Crash reports then go by themselves, at most one every
10 minutes and five a day. With **Crashes and slow sessions**, a session that ran badly sends one
too, at most one a day.

Without a connection: **Logs**, then **Export logs** makes a zip.
[Open an issue](https://github.com/Blazzer10200/neon-vi/issues/new/choose) and attach it.

## Where your files are

Setup installs Neon VI in `%LOCALAPPDATA%\NeonVI`. **Logs**, then **Open folder**, takes you to the
`logs` folder there.

| Folder or file | What it is |
| --- | --- |
| `current\` | The program as the release brought it. Every update replaces it. |
| `native\app\` | The engine the game runs from, and what it prepared from your game. |
| `native\data\` | Your settings and saves. |
| `native\cache\` | Prepared graphics and game data. |
| `native\bindings.ini` | Your keys. |
| `data\`, `cache\` | From version 3: its saves and settings, left as they were, and its shader cache. |
| `logs\` | The logs of the last three starts, and reports you made. |
| `options.ini`, `game-dir.txt` | The launcher's options and the path of your game folder. |
| `report-id.txt` | A random number that ties your reports together. |
| `auto-reports.txt` | The times of automatic reports, for their limits. |
| `%LOCALAPPDATA%\NeonVI Native Save Copies\` | Copies of your saves, outside the install folder: the newest five and the last one of each of the last 14 days you played. The portable version keeps them in its own folder, in `NeonVI Native Save Copies`. |
| `%LOCALAPPDATA%\NeonVI Save Copies\` | The same for the saves of version 3. |

## Source, license and credits

Neon VI runs on **Tequila** by **recompdev** and Xmarc. Tequila builds on the work of many others,
among them VK (skuzadev), EngineHook, larp-more-better, LarpSandwich Native (MochaMishu), Darner
(TrustNo1), Hustler (CoinTosser) and Fidelity (808squigg). Neon VI's own additions include fixes
from Mandy, PengVIn, Coroq, Suspect and VODKA, and the timing of MFG Unlocker (Michael Robles).
Import from Xbox: Based on Save Garage by NotHGM (https://github.com/NotHGM/save-garage), a modified
version and not the official one.
Neon VI is its own project, not an official Tequila release. Send reports about it to us, not to
them.

The engine is free software under **GPL-3.0-or-later**. Every release carries the exact source it
was built from, as `NeonVI-<version>-engine-source.zip`. The full list of credits is in
`engine\ATTRIBUTION.md` and on the launcher's About page. [NOTICE.md](NOTICE.md) lists what a
release contains, with its owner and license.

Multiplayer is [ZexM](https://getzexm.com) or [FasterMP](https://fastermp.app), launchers of their
own by other teams. The Multiplayer page takes you to their downloads, and opens ZexM once it is
installed. No part of either comes with Neon VI. Neither has been tried with version 4 yet.
