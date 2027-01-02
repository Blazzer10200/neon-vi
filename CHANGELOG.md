# What's new

Every release of Neon VI, newest first. The launcher shows the same notes when it offers an update.

## 4.0.4

- **Smoother on NVIDIA cards.** On almost every player's PC the graphics driver went on compiling shaders in the background, all through the game. That took processor time and made it stutter, most on cards with 8 GB. Neon VI now keeps it from that. You change nothing in Windows.
- **Less card memory while you drive.** Reflections ask for far less at once when a new area loads. With 8 GB or less, the Play page also names other programs that hold much of your card's memory.
- **3x and 4x frame generation on RTX 40 cards**: until now NVIDIA's software held them at 2x, whatever you picked. That limit is gone.
- **Super Jump and Auto Drive are back** in the trainer (`F2`): jump up to 40 metres high, or let your car drive to the waypoint, calm, fast or reckless. Steer or brake to take over.
- **Fewer crashes.** More faults of the game itself are caught, lists that ran full after hours of play are larger, and a lost graphics card ends the game with a message instead of a frozen picture.
- **Your saves are safer.** When Windows shuts down, a save still being written is waited for, and a save that did not finish is kept aside instead of deleted.
- **Picture**: far trees no longer vanish for a moment, glass behind slats keeps its light, dots on fences and leaves no longer stand still, and the finest light quality reaches the bottom of ultrawide and 4K pictures.
- **AMD cards**: two causes of a lost card are fixed, a full card stays faster, and FSR frame generation no longer draws your car twice. We have no AMD card here, so your reports help.
- **Menus in the game**: the FPS display sits right in the corner on every screen size, `F2` says when something did not work instead of "Done", and `F10` no longer offers what your card cannot do.
- **The launcher** opens once instead of twice, an update only replaces files that changed, automatic settings fit ultrawide screens, and every error message says what to do next.
- After the update the game prepares a few of its shaders again, once.
- **Tested**: the automated tests and scripted drives on our PC (RTX 4070 Ti SUPER). **Not tested yet**: a long play session, 8 GB and AMD cards, 3x and 4x, Super Jump and Auto Drive in the game. Please send a report if something is off.

## 4.0.3

- **Import from Xbox works right after an update.** In 4.0.2 it could say "A file of Neon VI is missing" until you pressed Play once.
- **Updates finish putting the engine in place** even if one of its files is in use for a moment while the launcher starts.
- **The Saves tab lists your story saves by name**, with how far each one is and when it was saved. Before, it showed only the date of the last change.
- **After an import, the launcher tells you** if a newer save on this PC may open with Continue. Pick the imported one in Load Game.
- **Tested**: a player brought a story save over from their Xbox with 4.0.2 and loaded it in the game, and the automated tests pass. **Not tested yet**: this version in a play session. Please send a report if something is off.

## 4.0.2

- **Played on Xbox? Bring your story with you (beta).** Library, Saves, Import saves, My Xbox finds your story saves in the Xbox cloud. Pick the ones you want and press Import.
- **How it works**: save and quit the game on your Xbox, wait a minute, and sign in to the Xbox app on this PC with the same account. Neon VI never sees your password, and nothing on your Xbox changes.
- **Your saves on this PC are copied first.** An Xbox save goes into the same slot as on the console. If that slot has a save, the launcher shows which one it replaces, and you can put the copy back.
- **The Play page shows how far the shaders are** when the game builds or loads them itself, with the time left and Play now when it can.
- **Tested**: reading the saves of a real Xbox account, importing on a copy of real PC saves, and the automated tests. **Not tested yet**: loading an imported Xbox save in Neon VI, and the new shader display in a real start. Please send a report if something is off.

## 4.0.1

- **The trainer is back**, as a slim card at the right of the screen: cheats, over 300 vehicles, 100 weapons, teleports, weather and time. `F2` opens it. Star what you use most, and nothing happens until you press Enter or A.
- **Controllers: hold View for settings, tap it twice for the trainer** (Create on PlayStation). View and Menu together no longer open the settings, unless you chose buttons of your own.
- **F10 changes nothing by accident.** Pick what you want, then press Apply once for all of it. Hold `V` (X, □) to see a change in the game first.
- **F10 shows what a choice costs your PC**: graphics card, processor and card memory, from none to high. Most of these are estimates, and the menu says which.
- **A smaller FPS display** in a corner. `F9` goes from the FPS alone to a short list, then off. Choose the corner, the size and what it shows in F10, FPS display.
- **Streamer mode works in the game now**: viewers of a stream or a recording do not see your menus, the trainer or messages, and you still do. F10, Streaming.
- **Messages, warnings and trophies share one small card** at the top, one at a time.
- **Easier on a controller**: the stick moves one way at a time, and LB and RB (L1, R1) jump through long pages and sliders.
- No new preparation of the game if you come from 4.0.0.
- **Still missing**: Super Jump, Auto Drive and your own mods.
- **Tested**: the automated tests of the new menus. **Not tested yet**: this version in a play session, and the trainer's cheats one by one. Please send a report if something is off.

## 4.0.0

- **A new engine.** Neon VI now runs the game on Tequila's Native engine, with our launcher, menus and fixes on top. On our test PC it draws about twice as many real frames as 3.19.0.
- **Your saves and settings come with you.** They are copied once; the old ones stay where they are.
- **The first start takes longer, once.** The launcher prepares your own copy of the game and shows how far it is: about 15 minutes on our PC. You can press Play now before it ends, but the game stutters at first.
- **Settings that fit your PC.** Automatic picks them by how fast your graphics card is and learns from your sessions. "Use my old settings" on the Play page brings yours back.
- **F10, all new**: the settings you change most in one row, everything else behind Tab. Type to find a setting, see a change with the game in view, and use the mouse, the keyboard or a controller (View and Menu together open it).
- **F9, all new**: one clean line at the top of the screen with your fps, graphics card, processor and card memory.
- **A clear view into the distance**: trees stay real much farther out, and the game's heat haze, which blurred everything far away, is off unless you turn it on (F10, Picture).
- **You need a card with Resizable BAR**, switched on in the PC's BIOS: RTX 30, RX 6000, Arc or newer. The launcher tells you if yours does not fit.
- **Not in this version**: the trainer, Super Jump, Auto Drive and your own mods. Keys you changed go back to the usual ones; set them again in F10, Controls.
- **Tested**: every automated test, and play on an RTX 4070 Ti SUPER with mouse and keyboard.
- **Not tested yet**: AMD and Intel cards, 8 GB cards, multiplayer and sessions longer than an hour.

## 3.19.0

- **The mouse camera no longer stutters**: the mouse is now read on its own thread by default (F10, Mouse: Separate mouse reading).
- **R reloads again in the Classic PC keys.** Since 3.18.0 it pressed the button that crouches. Ctrl still crouches, and key files we wrote update themselves.
- **The F10 menu keeps up with the pointer**: a highlighted row appears much sooner.
- **Less input delay**: pads, keys and the mouse are read right before each game step, and the game waits there instead of with your input already read.
- **Pad**: a short press is no longer lost in a long frame, and a PlayStation pad is read while it vibrates or lights up.
- **Fewer crashes and freezes**: after long pauses, when parts of things are already gone, and more room for the game's own jobs while something large loads. Saves and photos wait longer for their memory.
- **Picture**: shelf goods no longer make the light flicker, shallow water moves at the right speed, rain waits for the clouds, and more lamp shadows are drawn whole.
- **Sound**: a fix for parts of it playing out of order.
- No shader rebuild if you come from 3.18.0 or 3.18.1.
- Tested: every automated test, and short sessions on an RTX 4070 Ti SUPER with mouse and keyboard.
- **Not tested yet**: AMD cards, 8 GB cards, multiplayer and long sessions with this version.

## 3.18.1

- **FasterMP starts when the wrong game file is picked.** With `neonvi.exe` saved as the game, its launcher only said "exit code: 1". Neon VI now starts the right game file, and the Multiplayer page shows the setup in three steps, with a button that copies the path of each file.
- **The mouse pointer works on the game's own menus in FasterMP**, as it does in single player.
- **Keys FasterMP uses stay out of the game there**: holding left Alt no longer takes the mouse off the camera (right Alt still does), and in the Classic PC keys T opens the chat without the phone.
- **Keys that switch something now say so on screen**: `F5`, `F6`, `F11`, `[` and `]`. `F11` turns left and right into trigger keys for the safe drill; pressed by accident, it left you unable to turn. It now ends by itself after a second of walking forward.
- **Cleaner notices in the game**: the dark block and stripes around Neon VI's boxes are gone, and in HDR their shadows and the FPS panel's ground should look as they do without HDR. Notices stand above the map and phone calls; gold means look out, green means all clear.
- **All of Neon VI's own keys in one list**, with what each one does: Settings, Controls, Shortcuts. Find a setting finds them too.
- **Easier to find your way in the launcher**: the icons at the top right show their names, and Troubleshooting starts with everyday problems (keys, mouse, low fps, a long first start) before the error codes.
- **Better reports** when the mouse stops turning the camera or a PS5 controller drops out.
- No shader rebuild if you come from 3.18.0.
- Tested: every automated test, and the launcher's new pages in all 11 languages. In the game, 3.18.0 ran on a FasterMP server for 27 minutes on an RTX 4070 Ti SUPER without a crash; that session is where these faults showed.
- **Not tested yet**: this version's changes in the game, and the safe drill with `F11`.

## 3.18.0

- **All shaders are built again once.** The launcher asks for it before you play; how long it takes depends on your processor.
- **Mouse and keyboard**: R reloads (it was Ctrl alone), the mouse works where the game locks the camera, as in minigames, the wheel scrolls the phone's lists, and map markers land where you click, on ultrawide screens too. Keys you changed stay yours.
- **F10, Controls, new and off**: Toggle aim, Gentle gas and brake, Separate mouse reading and Fly with the mouse. Nitro can have a key of its own. The car camera waits while you look around with the mouse, if you have no setting of your own for it.
- **A controller that lies on the desk stays quiet** while you play with mouse and keyboard, and vibrates again when you pick it up.
- **Fast turns should look cleaner**: in a quick turn the game told DLSS and frame generation too small a movement, so your character could be drawn apart. It looked right in a short test in the game.
- **DLSS 5 (experimental)**: dark areas in HDR no longer turn grey, new rows Look, Strength and Model (F10, Picture, Fine tuning), no long stop when it is turned on, and it runs above 2x frame generation. If the game freezes, set frame generation to 2x.
- **Picture repairs**: black points on the sun, dark trails behind cars, broken power cables, steps on skin where clothes begin, squares in reflections and road markings, two see-through kitchen props, and fires left behind where an object had moved.
- **Frame rate**: many shaders are translated more tightly and twenty heavy fog and light programs are written by hand. An open F10 menu should cost far fewer frames. We have not measured the gain in the game.
- **Fewer crashes and freezes**: more than a dozen new guards for faults in the game's own code. Closing the window waits up to 10 seconds for a save, and saves no longer fail early at a high frame rate.
- **Multiplayer page**: ZexM and FasterMP side by side, with a button that copies the path of the program both ask for. On their servers your own mods stay out, and a notice in the game says when FasterMP did not load.
- Tested: every automated test, and short sessions in the game on an RTX 4070 Ti SUPER, DLSS 5 with 4x frame generation, with a build that lacked only the last multiplayer changes and a fix to the reset of the controls.
- **Not tested yet**: long sessions, most of the picture repairs one by one, joining a multiplayer server, and any graphics card but ours. AMD RX 9000: grey weapon wraps should be right again. If something feels wrong, please send a report from F10, Tools.

Much of this comes from other open source projects under the same license: Mandy, Coroq, Tequila, Darner, VODKA, Vodka Continued, VCRR, Bogdy's engine and larp. Thank you!

## 3.17.0

- **Far fewer white dots in reflections.** Walls, floors and other half-glossy surfaces showed fine white dots that crawled and shimmered, on every card and with every setting. On the gym wall we measured, about 300 dots became about 30.
- The two causes, found by recording each step of the picture: the reflection filter found no light for some pixels, and the step that blends frames threw good light away in whole patches. Both are repaired.
- **Not completely gone**: where a reflection really changes, for example when somebody walks past, a small patch can still sparkle for a moment.
- **Less grain where something has just moved away**, such as behind a car or at a runner's feet: glossy light there now starts from its surroundings. This part can be switched off with the Windows environment variable `NEONVI_GI_NEARBY_GLOSS` set to `0`.
- **FasterMP accepts Neon VI.** It said "No runner" and refused. Now: start the game once from Neon VI, then in FasterMP's Settings press Choose file, pick `NeonVI\current\bin\neonvi.exe`, and press Play there.
- In a FasterMP game your picture settings and controls come along and your story saves stay untouched. Your own mods and the trainer stay out, and the FPS panel is on F7, because F9 opens FasterMP's console.
- Frame rate: we saw no loss at that wall (about 31 frames per second before, 30 to 33 after). These were separate runs, not an exact comparison.
- Shader cache: no full rebuild if you come from 3.12.2 or later. Only the few changed shaders are built again at the first start.
- Tested: the two reflection repairs in the game on our PC (RTX 4070 Ti SUPER, Ray Reconstruction on), and every automated test of the layer and the launcher.
- **Not tested yet**: joining a FasterMP server with this version, wet roads and cars at night, long drives, and any graphics card but ours. If reflections look smeared or lag behind, please send a report from F10, Tools.

## 3.16.0

- **Less grain, sharper picture** on GeForce RTX 40 and 50 cards with 16 GB or more: the automatic settings now turn Ray Reconstruction on and add a little sharpening. On our card, flicker in shade fell to about a third, for 1 to 3 fps.
- **Your own settings stay yours**: if you set the picture yourself (Manual), nothing changes. To get the new picture, choose Automatic on the Picture page of the settings.
- **Setup recommends Series X on those cards**: full textures, shadows and hair, at a lower frame rate. Series S stays the recommendation on every other card. The profile you play with now is not changed.
- **Three of the game's shaders are replaced by leaner ones**: fog, lamp light in fog, and the measuring of brightness. They come from the open source project Tequila (GPL-3.0). We have not measured how much they gain here.
- **Trainer, Teleport**: a teleport now also waits for the characters' animations. This is aimed at a crash that players reported, and is not confirmed yet.
- To try: the Windows environment variable `NEONVI_BY_HAND_SORTS` set to `1` turns on faster sorting of the objects' pieces, from the open source project Coroq. It is off because nobody has played with it yet.
- Shader cache: no full rebuild if you come from 3.12.2 or later. Only the three replaced shaders are built again at the first start.
- Tested: 18 minutes in the game on our PC (RTX 4070 Ti SUPER, Series X) without a crash, and every automated test of the layer and the launcher.
- **Not tested yet**: the new picture settings at night, on car glass and while driving; the new teleport wait; and any graphics card but ours. If something looks wrong, please send a report from F10, Tools.

## 3.15.0

- **Sharper far trees**: with DLSS or FSR on, trees in the distance and other flat stand-ins now use a finer picture. New row in F10, Picture: "Far tree sharpness". It is on, and you can switch it while you play to compare.
- **Processor, three changes to the game's threads**: its busy workers no longer push everything else aside, Windows' boost for threads that wake up stays on, and a worker going to sleep no longer misses a new job. Another project saw a small gain; **we have not measured one**.
- **Graphics memory**: the data nearly every object needs is now among the last things Windows moves off the card when memory runs short.
- **Eight new guards for crashes in the game's own code**: menu pages, missing parts of people and objects, objects without a model, scripts that call something that is gone, legs on uneven ground, fast collisions, teleports while the world still fills, and one explosion effect.
- **AMD Radeon**: memory of ray tracing stays in place while it is in use. In a related project this ended a crash after teleports on an RX 9060 XT. We have no Radeon, so this is **not confirmed here**.
- AMD Radeon, to try: the Windows environment variable `NEONVI_AMD_SHADOW_TRANSLATION` set to `1` runs the sun's shadows in a form other projects found faster on Radeon cards. It is off, because shadows can look less steady with it.
- Each change can be switched off by an environment variable of its own. The list is `docs/environment-variables.md` in the layer's source zip of this release.
- Much of this comes from other open source projects under the same license: PengVIn, Suspect, Darner, Mandy, VCRR and vodka-continued. Thank you!
- No shader cache rebuild with this update, if 3.12.2 or later has already built it.
- Tested: every automated test of the layer and the launcher, and a second review of every change.
- **Not tested yet**: this version has not been played. If something looks or runs worse than in 3.14.0, please send a report from F10, Tools.

## 3.14.0

- **Trainer, Auto Drive to the waypoint** (Vehicles): your car drives there by itself. Calm obeys traffic; Fast and Reckless do not. Steer, accelerate or brake to take over.
- **Trainer, Super jump** (Player): while it is on, every jump goes as high as you choose, 2 to 40 metres, and the landing should not hurt. The old row of that name is now called Launch upwards.
- **Trainer, Vehicle jump** (Vehicles): while it is on, the horn makes the vehicle you drive hop, 1 to 10 metres.
- **Trainer, No-clip** (Teleport): fly through walls where you look, on foot or in a vehicle. Land before you switch it off.
- The trainer now says in the corner of the game why a row did nothing, for example when no waypoint is set. Before, those messages were never shown.
- Auto Drive, Super jump and Vehicle jump follow Kerosene, the open source trainer by ACDevkit on GitHub (MIT). Thank you!
- **Teleport and Repair in a car**: two crash reports ended right after one of them. Both now wait up to three seconds until the game has finished its work on the car and everyone in it. This is the **likely** cause, not a proven one.
- **Launcher updates**: a download whose server stops answering is given up after a minute, and "Try again" works at once. Before, it could stay at "downloading" until you restarted the launcher.
- One more guard for a crash while the game starts.
- No shader cache rebuild with this update, if 3.13.0 has already built it.
- Tested: every automated test of the layer and the launcher, and the trainer in a simulator.
- **Not tested yet**: this version has not been played, so none of the new trainer rows has been seen in the game.

## 3.13.0

- **Library, a new page in the launcher**: your save copies (put one back, or import a save), your mods (order, on and off), your trophies and your photos.
- **The launcher in eleven languages**: German, Spanish, French, Italian, Polish, Brazilian Portuguese, Russian, Turkish, Simplified and Traditional Chinese, and English. It follows the language chosen in F10.
- **Settings in the launcher**: change every key under Controls, search all tabs, choose HDR, and export or import all F10 settings as one file. The Overlay tab is gone; F10, Overlay sets the FPS panel.
- **Photos and trophies**: Photo Mode pictures are saved in your Pictures folder, under Neon VI. The game's own trophies are counted, and a notice names each new one.
- **HDR, white skies and streets**: a peak brightness above what your screen can show turns bright areas plain white. "Default" now gives your screen's own peak again after you have tried another value. If you set a peak yourself and bright places look white, set it back to Default.
- **Textures**: sharper at flat angles (16x filtering). Far texture sharpness in F10 now has three steps: Off, On (gentler than before) and Full (the old On).
- **Fewer hitches and crashes**: five changes for smoother play, such as keeping the graphics card awake in menus, and nine new guards for places where the game used to stop itself.
- **Exposure**: the game's brightness measurement now waits until its counters are empty. In the larp project this ended white flashes on an Intel Arc card.
- Surround speakers are recognised by their number of channels. Much of this release comes from the Tequila project, which shares its code under the same license.
- No shader cache rebuild with this update, if 3.12.2 has already built it.
- Tested: every automated test of the layer and the launcher, and two short sessions in the game on an RTX 4070 Ti SUPER without a crash.
- **Not tested yet**: the "Default" fix for HDR in the game, taking a photo, earning a trophy, changing the mod order and surround sound in the game, and anything on an AMD or Intel card. The gain in smoothness was not measured.

## 3.12.2

- **AMD Radeon, blocks in sunlight and around lamps**: four likely causes of the square blocks a Radeon player sees are fixed. Each one is a fault that players of related projects had on their own Radeon cards. We have none, so this is **not confirmed yet**.
- Still blocks on a Radeon? Please send a report from F10, Tools, while you see them, and say which light it is.
- AMD Radeon RX 7000: people no longer lose their body in reflections (from the larp project).
- **Cards with 14 GB or more**: memory that large models leave behind is given back, up to 2 GB. Cards up to 16 GB also pack small copies tighter.
- Textures that got no memory for their first copy no longer show garbage, and three rare crash causes are closed (from the larp project).
- Pictures larger than 3152 × 1774: rays in reflections read the right record.
- **Launcher, controller**: B leaves every question and the error screen, and left and right change the frame cap and the texture budget.
- Launcher: lists in Settings open whole, a refused update says why, and it rests while you do not look at it.
- Automatic settings: a frame rate you capped yourself no longer counts as a slow PC. Reports no longer name your headphones.
- **First start**: the game's shaders are translated again, so it loads longer once. The graphics driver's finished shaders are kept, except the changed ones.
- **Not tested yet**: this version has not been played, and nothing in it has run on an AMD card.

## 3.12.1

- **Textures that stay blurry while you drive**: the oldest waiting textures are now loaded first. Before, newer ones could go ahead of them and hold up all the rest. From the larp project, which measured about 30% less late texture detail on an RTX 3070, in the city and on the highway.
- **AMD Radeon on processors with fewer than 24 threads**: the game's waits no longer keep the processor busy. On a player's 8-core PC, processor use at the same frame rate had gone up by 11 to 12 points since 3.10.0, and this is the likely cause. `wake_workers = on` in `options.ini` turns it back on.
- **Reports after rough sessions**: if you allow it, the launcher now sends a report by itself after a session with a low frame rate, many long freezes or too little card memory, at most one a day. Play asks first, also if you already allowed crash reports. Settings, General changes it.
- Low frame rate on a Radeon? Check the console profile on the Play page: Series S is the lighter one and the one we recommend.
- No shader cache rebuild with this update, if 3.12.0 has already built it.
- Tested: every automated test of the layer and the launcher.
- **Not tested yet**: this version has not been played, nothing in it has been measured on an AMD card, and no report of a rough session has gone out from a real one.

## 3.12.0

- **Field of view**: four new settings in F10, Screen, for on foot and driving, in third and in first person. Each goes from 80 to 120 degrees and changes at once. A scope keeps its zoom, and cutscenes keep the game's own view. Your first-person setting from before is carried over to the closest choice.
- **Lamp shadows in rooms**: the likely cause of the blocky lamp shadows a Radeon player reported is fixed. Places where many lamps overlap no longer turn into dark boxes, and shadows from lamps are written the way the game's lighting reads them.
- Picture, on every card: less standing grain in reflections, and bounced light at the Low setting keeps its history instead of starting over each frame. Sun shadows on hair, fences and palms are steadier.
- NVIDIA: fewer bright specks on roads under headlights, on many more road types than before. DLSS samples the picture at more positions, for a steadier image, and frame generation starts clean after a load or a hitch.
- AMD Radeon: less graphics memory used for the game's volumes, and a fix meant to keep the graphics driver from reading the wrong texture. A crash fix for RX 6000 cards in cutscenes and damage effects.
- Crashes and freezes: jobs for objects that are already gone, reads of missing data in the game's scripts, full texture lists and a hang while waiting are caught, and the game goes on. A setting that rebuilds the picture waits until the game can take it.
- PCs with less than 22 GB of memory: game files on an SSD are read without filling Windows' file cache, for fewer stutters.
- Most of these fixes come from the larp project.
- **Shader cache rebuild**: the first start after this update builds the game's shaders again. That took about 20 minutes on our PC, and 48 minutes on a player's Radeon PC. Let it finish once.
- Tested: every automated test of the layer and the launcher, and all 25,889 of the game's shaders translated with the old and the new version for NVIDIA and AMD cards. No shader stopped working in that check.
- **Not tested yet**: this version has not been played: not the field of view settings, not the picture and crash fixes, and nothing on an AMD card. At a wide view, on-screen markers and the phone's camera may look off. If something is worse than before, please send a report.

## 3.11.0

- **Multiplayer has moved to ZexM** (getzexm.com), a free launcher by another team with roleplay servers. The Multiplayer page gets it or opens it. Neon VI's own server list, hosting and invite codes are gone. ZexM needs its own account and is still in beta.
- **Mouse and keyboard play the game**, in the story and in multiplayer, without setting anything: click in the game to start. Other keyboard layouts keep the keys' places. `F6` lets the mouse go. A controller works as before, and you can switch at any time.
- F10, Controls: the device, mouse and aiming speed, invert, and a Keys page where you change a key by pressing the new one. Buttons shown in the game follow what you play with. The mouse works in the game's menus, and the wheel zooms a scope.
- **Your saves are safer.** The launcher now keeps copies outside its own folder, at its start and after each game, and puts them back if a new Setup or an uninstall emptied it. This starts with this version: update from inside the launcher, never by running Setup over it.
- Neon VI works as the program ZexM starts the game with, and keeps your window mode, FPS panel and controller settings there. While the chat, the console or a page is open, the game gets no clicks or movement. The trainer stays off in ZexM.
- Windows display scaling (125 % and more): the game now uses the screen's real pixels, so ZexM's HUD and pages are no longer blurry.
- A picture change made in F10 is no longer undone by saving another setting in the launcher while the picture is on Automatic.
- The mouse and controller fixes also cover smaller faults: rumble stops when the game closes, a double-click no longer confirms Restart or Reset, and F10's Restart is refused in a ZexM game, where it would have left the server.
- Automatic crash reports made from this version on are dropped, not sent later, once you turn them off. Before a fix runs as administrator, the DLLs beside Neon VI are checked too.
- **Shader cache**: no rebuild when you come from 3.10.1. ZexM prepares the game again after each Neon VI update, quickly when the shaders did not change.
- Tested: every automated test of the layer and the launcher, and two ZexM sessions on an earlier build of this version, before mouse and keyboard (RTX 4070 Ti SUPER).
- **Not tested yet**: this build has not been played, in story mode or in ZexM. That includes mouse and keyboard.

## 3.10.1

- AMD Radeon, underwater: the haze in the water is drawn again. The game's two shaders for it did not translate for Radeon cards and were left out, the likely cause of the white starbursts a player saw under water.
- AMD Radeon: a change of the upscaler or its mode in F10 now takes effect at the next start. Other builds' reports show it could crash the graphics card's driver while playing. F10's Restart brings you back.
- Crashes: a scene with more objects than the game's list holds no longer crashes it, a few of them are left out for that frame. Two known crashes in the game's mission scripts and character search are caught, and the game goes on. A texture that is not ready no longer crashes it.
- Picture and loading, on every card: game data read from disk always reaches the graphics card, also while a save loads. Data coming back from the card is read only once it is complete. Objects seen in ray traced reflections no longer take a wrong colour from the data beside theirs.
- HDR looks at the monitor the game is on, not always the first one.
- PlayStation controllers: a rumble or trigger command that does not arrive is sent again, so a rumble is not lost and does not get stuck on.
- When the graphics card stops responding, the report is written in full before the game closes, so reports help more.
- **Shader cache**: no full rebuild. Only a few water shaders are built again at the first start.
- Tested: every layer and launcher automated test, and the new graphics card tests on our PC (RTX 4070 Ti SUPER). The two water shaders were loaded the way a Radeon card would, and compiled by the driver of our NVIDIA card.
- **Not tested yet**: this version in the game, the Radeon changes on a Radeon card, and this version arriving through an update.

## 3.10.0

- AMD Radeon, first fixes from a player's reports: the shader that crashed the Radeon driver at each start (dust and leaves around trees) is written in a form the driver takes, so that effect should be back. Ray traced shadows and reflections no longer run on data that is not built yet right after loading, the likely cause of the crash when a save opens.
- AMD Radeon, frame rate: the game hands the card its data in fewer steps, and its big shaders need less room on the card. On processors with 12 threads or more, the game's helper threads wake up sooner. If a session gets worse, put `wake_workers = off` in `options.ini`.
- Picture, on every card: fewer bright speckles on roads under headlights, lamp shadows without blocky edges, less grain right after you turn, fewer dots in lamp haze, and shadows from lamps that sit where they should.
- F10, Picture has a new Shade cleanup row (off, light, strong) for grain in shade. It is off by default.
- Frame generation at 3x to 6x: every made-up frame has its own place between the real ones, for more even motion.
- PlayStation controllers are read directly, so the game reaches their triggers, light bar, touchpad and haptics.
- Trainer: add cash, six stars, and a teleport that waits for the ground to load.
- Launcher: a friend's invite code or address in the search field joins their server. Errors say what to do next, Try again repeats what failed, and the first shader build warns when disk space or memory is low.
- Multiplayer: chat with All and Near, typing works again after you switch windows, and ten fixes from FasterMP for cars, characters and crashes.
- **Shader cache rebuild**: the first start after this update builds the game's shaders again. That took about 20 minutes on our PC and can take longer on yours. Let it finish once.
- Tested: every layer and launcher automated test, and all 19,107 of the game's shaders translated and checked for NVIDIA and AMD cards.
- **Not tested yet**: this version in the game, any of the AMD work on an AMD card, the new picture fixes by eye, PlayStation controllers on this version, and multiplayer.

## 3.9.0

- Frame generation above 2x now works on RTX 40 cards: at 3x to 6x every made-up frame is shown at its own moment. Before, they all showed the same halfway picture. The higher you go, the more delay you feel on the controls; 2x stays the best place to start.
- **DLSS 5 (experimental)**: NVIDIA's AI redraws light, skin and materials on the finished picture. Off by default, for RTX cards with driver 610.88 or newer. Install it in the launcher under Settings, Picture (745 MB download), then pick Light, Balanced or Full there or in F10. RTX 20, 30 and 40 cards use a version of NVIDIA's file changed by others; neither file is part of Neon VI.
- On RTX 40, DLSS 5 pauses itself while frame generation is above 2x, because the two together can freeze the graphics card. After a crash with DLSS 5 on, the next start leaves it off.
- The game's window uses your monitor's real pixels, so multiplayer menus are sharp when Windows scaling is on.
- Multiplayer: SixM build 197. The F3 menu shows characters by readable names, picks wait until the last change is done, and Play stays on the Multiplayer page.
- No shader cache rebuild.
- Tested: every layer and launcher automated test. Frame generation at 2x, 3x and 4x was tried in the game for a few minutes on our PC (RTX 4070 Ti SUPER, 16 GB) at 2560x1440. DLSS 5 was run on that card outside the game only.
- **Not tested yet**: DLSS 5 in the game, 5x and 6x in the game, any of this on RTX 20, 30 or 50, an AMD or Intel card, this version's multiplayer, and this version arriving through an update.

## 3.8.0

- The F10 menu is rebuilt: six tabs (Picture, Smoothness, Screen, Controls, Overlay, Tools) with fewer, merged rows, and the game's own options under Picture, Engine settings.
- The F9 FPS panel is drawn anew, as a block in a corner or a bar along an edge. It can now show processor use, RAM and the card's temperature, and it counts only frames that reached the screen.
- F10's Restart works as it should: the new run waits until the old one has ended and a save in progress may finish, and the launcher keeps its Stop button for the restarted game.
- Picture, from VODKA: hair no longer flashes grey, car glass shimmers less with Ray Reconstruction, and some textures that were read too coarsely are smooth again.
- Smoother play, from larp and VODKA: movie, audio and graphics calls hold each other up less, copies use graphics memory that is already there, and a long hitch no longer runs the game out of its frame jobs, which could stop it.
- Your settings are safer: a settings file that cannot be read at that moment is never written over, and a copy (`.bak`) is kept before the first change of a run. A DLSS preset your driver refuses leaves the one before it in use.
- Automatic picture settings: on an RTX card they now pick DLSS preset J with Ray Reconstruction off. They also look at the frame rate of your sessions: two slow ones in a row make the upscaler one step lighter, two good ones give it back.
- First start on a new PC: the Visual C++ files the game needs come with Neon VI, a card that cannot run the game is named, and the error screen has a way back.
- No shader cache rebuild.
- Tested: every layer and launcher automated test. The builds leading up to this one were played for about 48 minutes in all on our PC (RTX 4070 Ti SUPER, 16 GB) at 2560x1440.
- **Not tested yet**: this exact build in the game, the Restart fix outside automated tests, an 8 GB card, an AMD or Intel card, the first start on a PC without the Visual C++ files, multiplayer, and this version arriving through an update.

## 3.7.0

- AMD Radeon cards, first support: the game no longer goes down when the Radeon driver's shader compiler crashes on a pipeline (that pipeline is left out and noted in the log), two shader translation fixes are on by default there, and the copy queue and view heaps are set up the way the Radeon driver needs. We have no Radeon card: nothing of this has run on one yet, so please send a report from the launcher after your first session.
- The F10 menu and the launcher know your card. On a card that is not NVIDIA, the NVIDIA-only rows are gone, DLSS entries say "Needs an NVIDIA card", and a DLSS setting kept from before runs as FSR instead of dropping to the game's own upscaler. FSR's frame generation goes up to 2x; the launcher says so.
- Five ports from the Tequila and Whiskey forks, on by default: a cheaper wait on the graphics queue, texture trimming and compaction on a thread of their own, helper threads kept for the whole run, and DLSS and Ray Reconstruction reading inputs cleaned of broken values. Each has a switch to turn it off (`docs/environment-variables.md` in the source).
- Disk space: compiled pipelines left behind by earlier versions are removed once they have gone unused for two weeks. One cache here held 14.4 GB of them for 84,407 pipelines in use. Nothing to do: the space comes back by itself from two weeks after this update.
- Problem reports sent between December 14 and 20 were refused by our server and never arrived. That is fixed: if you sent one in those days, please send it again. A report that cannot be sent is now kept and sent at the next start, and reports name the card and the upscaler that ran.
- The first start after this update translates the game's shaders again, so it loads longer once.
- **Never tested**: anything on an AMD or Intel card; the two-week removal of old pipelines (its marking is unit-tested, no cache here is old enough to be swept yet); the report retry outside unit tests; the five ports together for longer than five minutes.

## 3.6.0

- Less flicker on shaded surfaces: the half-resolution sun shadow is rebuilt from four fixed neighbours instead of a pattern that turned every frame, sun-shadow rays take the nearest surface they hit, and reflections on thinly covered glass no longer flash (from two open VODKA changes, #2259 and #574).
- If shaded walls and balcony undersides still shimmer with DLSS, try DLSS preset J in the F10 menu: on our PC it hid most of it. The default stays M.
- Shadows and water: lamp shadows are no longer too dark after their blur, shadow rays no longer read a neighbour's unfinished tile, and the underwater light volume keeps its slices (from larp and VODKA).
- Shader translation fixes from larp: five corrections to how console shaders become PC ones.
- Streaming and stability, from larp, VODKA and Xiaohu: steadier texture streaming, ray-tracing memory given back sooner, a leak of descriptor heaps closed, and room for 40,000 draw records instead of 20,000 in busy scenes.
- New and off unless you turn them on: whiter sunlight (F10, Display), a full-detail reflection grid, and two cleanup passes for bounced light (`NEONVI_GI_DESPECKLE`, `NEONVI_GI_HOLE_FILL`).
- The launcher: the updates panel matches the pages, an update to take is one clear button, Multiplayer has a Jump back in button and says why a server list is empty.
- SixM: a picked character is found reliably, and an early pick waits instead of being dropped.
- Shader cache rebuild: yes, once, at the first start after updating (several minutes).
- Tested: every layer automated test (2,397); this layer in three sessions on our PC (RTX 4070 Ti SUPER, 16 GB) at 2560x1440, 15 minutes in all, no error lines.
- Not tested yet: a long session, an 8 GB card, multiplayer and the SixM change in the game, the switches that are off, and this version arriving through an update.

## 3.5.1

- The Multiplayer page shows in installed copies: 3.5.0's launcher looked for SixM one folder above where the update puts it, so only Single Player showed.
- The layer and SixM are 3.5.0's, unchanged. No shader cache rebuild.
- Tested: every launcher automated test.
- Not tested yet: multiplayer in the game, and this version arriving through an update.

## 3.5.0

- Multiplayer is here: the Multiplayer page lists SixM servers (one on your own PC first) and Play joins the one you pick. The launcher brings SixM and its updates; SixM's own updater stays off.
- SixM has the Neon VI look: notices one at a time at the top, the F8 server browser and SixM's menus in the launcher's colours and type.
- On servers that run the new SixM resources: a quieter chat, the players list while you hold F3 (or LB + Left) with who is talking, the F3 menu on a tap, and a voice icon above the minimap with the names of nearby talkers. Other servers keep their own pages.
- Streaming and stability fixes from larp: streaming memory is lent while the game waits on its streaming pause, small streaming categories keep their share when the budget is lowered, a game queue that could wait on itself no longer hangs, and DLSS frame generation restarts after a silent stall and resets after long gaps.
- No shader cache rebuild.
- Tested: every layer automated test (2,341), every SixM one (3,512) and every launcher one; SixM's pages checked in a browser.
- Not tested yet: any of this in the game, multiplayer in a release install, an 8 GB card, and this version arriving through an update.

## 3.4.0

- A new look in the game, to match the launcher: the F10 menu, the F9 performance panel, the shader-build card at the top, the pill that fills while you hold View, the tips cards and the trainer's side menu.
- Trainer: the unlock warning is gone. The first time it opens in a session it copies your saves without asking (the newest five copies are kept); if the copy fails, it stays closed, says why and tries again the next time.
- The launcher has a new look on every page.
- Co-op is gone; multiplayer is SixM, on the Multiplayer page. An older install's co-op plugin is switched off at every start.
- No shader cache rebuild.
- Tested: every layer automated test (2,307) and every launcher one (154); this layer in a 2-minute session on our PC (RTX 4070 Ti SUPER, 16 GB) at 2560x1440, no error lines.
- Not tested yet: a long session, an 8 GB card, this version arriving through an update.

## 3.3.0

- Lamps and muzzle flashes no longer leave hard-edged, grainy boxes of light: the game's point and capsule lights read their lamp shapes the way the console does (from VODKA v0.8.0).
- New in the F10 menu: Ray Reconstruction on or off, the DLSS preset (M, L, K or J; marked unused while Ray Reconstruction runs), HDR peak brightness, black level and brightness, and at the next start HDR itself and HDR HUD brightness (from VODKA v0.8.1).
- New in the F10 menu: stick sensitivity (25 to 200 %) and a linear or quadratic curve for each stick, which leave menus and the weapon wheel at the full stick; frame-rate caps of 20 and 120; draw distance, crowd density and traffic density, all changing live; a first-person field of view from 70 to 120 degrees; the aim and speed vignette on or off (at the next start); an optional rain fix for free roam, off unless you turn it on (from VODKA v0.8.1).
- Sharpening: choose RCAS, CAS or NVIDIA Image Scaling (the default, as before); Far texture sharpness and Color warmth, also on the launcher's Picture page.
- HDR no longer starts dim: the black level is nudged for one frame once the world is drawn (from VODKA v0.8.1).
- VODKA's 15 hand-written shaders for the busiest passes: 0.3 to 0.5 ms less card time a frame on our PC.
- Stability (from VODKA v0.8.1): oversized compute dispatches split in parts; one crash report, not dozens, when the graphics card drops out; the picture always goes to the game's own window; faster cleanup of texture views; memory pages are no longer reused while the game still writes them; controller sticks rest at exactly centre; F10 ignores the controller while the game window is in the background.
- Launcher: system DLLs load from Windows' own folder only; an options file saved with a byte-order mark is read correctly; automatic settings keep the frame-rate cap between 30 and 60.
- This update rebuilds the shader cache once. Play asks for it first.
- Tested: every layer automated test (2,294) and every launcher one (165); a 25-minute session on our PC (RTX 4070 Ti SUPER, 16 GB) at 2560x1440: median 38.1 fps, 9.6 long frames per 10 minutes, no error lines; the light fix in a 6-minute session, no error lines.
- Not tested yet: the stick, crowd, traffic, field of view, vignette, rain and sharpener settings in play, an 8 GB card, and this version arriving through an update.

## 3.2.1

- Trainer: tap View twice quickly to open it (a single tap still reaches the game). The world pauses or slows while it is open, as the F10 menu's setting says, and the unlock warning shows only once.
- Trainer: a new Weapons row, Fix an empty throwables slot, for when a gun store says your explosives are full but the weapon wheel's slot is empty (seen on Lucia): it clears frag grenades, sticky bombs and molotovs so you can buy them again. Your save is never edited.
- F10 menu: A opens a row's list of choices, and left or right on the D-pad no longer changes a setting by accident.
- HDR: DLSS frame generation is told the picture is HDR10, and the interface's see-through edges are blended correctly over HDR (from larp #251 and #240).
- DLSS starts its history fresh after a pause of more than a second, so the first frames after a menu or a load do not smear (from larp #239).
- Stability: game-data reads that Windows refuses for lack of resources (error 1450) are retried in smaller pieces instead of stopping the game (larp #255); a controller that fails to open is tried again (larp #285); oversized compute dispatches are cut to the card's limit (larp #286); fixes to texture updates after the layer's own writes and to overlapping audio buffers (larp #207, #238).
- Loading threads run at normal priority, so a line of dialogue or a message on screen no longer comes late on CPUs with few cores (larp #233).
- No shader cache rebuild.
- Tested: every layer automated test (2,208) and every launcher one (163); this layer in a 19-minute session on our PC (RTX 4070 Ti SUPER, 16 GB; the throwables row's wording changed after): median 38.5 fps, 3.6 long frames per 10 minutes, no error lines, clean exit; the throwables fix took Lucia's three stuck types from 5 to 0 and the store sold grenades again.
- Not tested yet: an 8 GB card, this version arriving through an update.

## 3.2.0

- Things at the edge of the screen are no longer culled by mistake: the layer's depth-pyramid sampling honours the game's border, level bias and level clamp settings, as the console does (from larp #171). On our PC the blocky edges along car windshields are gone.
- Water: the water lights' tiled version is ported, for the dark strips in open water when the camera pans (from VODKA v0.7.7, #2585).
- On PCs with at least 14 GB of card memory and 20 GB of RAM, streamed geometry is made whole instead of tile-mapped, so it no longer waits on the card's tile mapping (from larp #5499 and #6792).
- 8 GB graphics cards: the layer's heaps use VODKA v0.7.7's smaller layout by itself under a 10 GB budget, so less card memory sits idle in half-used heaps; streamed geometry's tile mappings go on the copy queue (from larp #134).
- When Windows runs short of memory commit, the layer gives back its kept spare texture levels sooner (from larp #123). Ray tracing updates reuse the indices decoded for their full build (from larp #6364), and a missing wait after the distant windows' light culling is added (from larp #142).
- Safety: the game's log no longer writes the key of the launcher's link to the game, every start from the launcher gets such a key, and the Logs page keeps it off the screen. Samplers the game describes in ways D3D12 does not take are made legal on every card.
- The launcher's top bar says Single Player in the middle; Settings, Logs and About are small icons beside the version.
- This update rebuilds the shader cache once. Play asks for it first: the game opens, builds the shaders and closes by itself (13 to 21 minutes on our PC), then you press Play.
- Tested: every layer automated test (2,190) and every launcher one (163); this build in a 52-minute session on our PC (RTX 4070 Ti SUPER, 16 GB): median 40.6 fps, 6.8 long frames per 10 minutes, no error lines, clean exit.
- Not tested yet: an 8 GB card, this version arriving through an update, and the water lights where they change anything.

## 3.1.1

- Entering the world stalls less: the passes Ray Reconstruction and sharpening need are made while the game loads, not on your first frame in the world (that freeze went from 1.15 to 0.6 seconds on our PC).
- On cards with less than 10 GB, the spare DLSS upscaler is let go once Ray Reconstruction runs steadily, which leaves more card memory for the game (from VODKA's idea).
- The launcher's shader build page counts the way the game does, and gives a time left once it can estimate one; reports list the settings that were in force; the graphics scheduling note shows only when it is really switched off.
- Long frames in the log name what they waited on, step by step, so reports can tell texture loading, first-use work and waiting on the card apart.
- No shader cache rebuild: your cache from 3.1.0 is kept.
- Tested: every layer automated test and every launcher one (158); a 24-minute city session on our PC (RTX 4070 Ti SUPER, 16 GB): 5 long frames per 10 minutes, none over a quarter second after entering the world, no error lines, clean exit.
- Not tested yet: an 8 GB card, this version arriving through an update, and co-op.

## 3.1.0

- A new F10 menu: a panel at the left with the tabs and their rows, the game live beside it. Hold View for a second to open or close it (a small bar at the bottom fills as you hold). Left and right change a row at once; X puts the row back to what it was when you opened the menu, and Y shows the old value until your next press. Each tab counts what you changed, and a frame-rate card sits under the tabs.
- The world waits while F10 is open (F10 > Menu > World while open: paused, slowed or running; never during co-op), and the menu clicks softly as you move (Menu sounds: soft, full or off).
- The trainer has its own menu: hold View and the D-pad's right for a second once you are in the world. It opens beside the game at the right, on your Favorites (Y adds or removes one, X moves it up), and LB and RB go through its pages. The F10 menu no longer has a Trainer tab; F10 > Game > Trainer shortcut switches the shortcut off.
- The F9 performance panel steps aside while F10 is open, and its distance from the screen's edge is yours to choose (flush, close or roomy; F10 > Overlay or the launcher's Overlay tab).
- Streamer mode: its clean picture also hides the F10 frame-rate card. Play now saves Settings you changed and did not save yet, so streamer mode switched on and then Play really starts the game with it.
- Picture: DLSS Ray Reconstruction is on for NVIDIA cards (from VODKA); the sun no longer flickers between light and shade after loading, and far objects no longer flicker; lamp-lit character shadows are smooth (from larp #5912 and #5601); Alt+Tab under HDR no longer flashes white; and several shader fixes from larp.
- The launcher can send a crash report by itself when the game ends abnormally, only if you allow it (Play asks once). About has Verify files and Repair.
- Safety fixes from a full review: Apply fix runs as administrator only the game file this release shipped, a network folder named in the game's settings is never contacted, and a log bundle no longer carries the key of the launcher's link to the game.
- This update rebuilds the shader cache once. Play asks for it first: the game opens, builds the shaders and closes by itself, then you press Play.
- Tested: every layer automated test (2,121) and every launcher one (154); the new menu, the trainer's menu and streamer mode in play sessions of 30, 12 and 3 minutes on our PC (RTX 4070 Ti SUPER, 16 GB: no errors, clean exits).
- Not tested yet: an 8 GB card, this version arriving through an update, Repair on an installed copy, an automatic report after a real crash, and co-op.
## 3.0.3

- Textures that the game shows through a second format (it reads the same picture as another kind of texture) are copied again after the game draws into the original, so they no longer stay stale or flicker until the next change (from larp #6694; Xiaohu ships the same fix).
- After the graphics card is lost or runs out of memory, the layer stops retrying the pipeline it was making instead of trying it again and again (from larp #4682).
- No shader cache rebuild: your cache from 3.0.0 is kept.
- Tested: every layer automated test (1,933, 8 of them new); the layer builds and packs. 3.0.2, which this builds on, was played for about 6 hours on our PC over three sessions.
- Not tested yet: this version in a play session, an 8 GB card, and this version arriving through an update.

## 3.0.2

- Reports now show whether 3.0.1's sun-shadow smoothing was on, off or in its every-other-frame test mode when you marked a moment, so a report about shadow static tells us which one you saw.
- No shader cache rebuild: your cache from 3.0.0 is kept.
- Tested: every layer automated test, including a new one for this; the layer builds and packs.
- Not tested yet: the smoothing in a play session (neither 3.0.1 nor 3.0.2 has been run in the game), an 8 GB card, and this version arriving through an update.

## 3.0.1

- Less static in sunlit shadows: the soft edges of sun shadows (worst where furniture meets the floor in a sunny room) are drawn by the game as a fine dither that changes every frame. The layer now smooths that dither once a frame, only where light meets shadow and only across the same surface, before the game lights the scene (from larp issue #6617, measured there on an AMD card).
- If the static still bothers you, raising Global illumination quality in the F10 Graphics tab to high helps as well (takes effect after a restart).
- No shader cache rebuild: your cache from 3.0.0 is kept.
- Tested: every layer automated test; the layer builds and packs.
- Not tested yet: the smoothing in a play session (this release has not been run in the game), an 8 GB card, and this version arriving through an update.

## 3.0.0

- Smoother close-ups on NVIDIA cards: the shadow pass for characters and hair no longer runs in a slow lockstep form on 32-lane graphics cards (from Whiskey v0.1.2, which measured about 66 ms down to 1 ms for that pass on an RTX 3080 Ti).
- Fewer small stutters: the layer no longer holds a frame to tidy texture memory while another thread is busy with it, and it batches the small copies the game asks for each frame (from VODKA v0.7.1).
- 8 GB graphics cards: texture memory is tidied earlier, before the card runs short, and upload memory is reused instead of growing.
- Picture fixes: green and orange-red fringes along water and shorelines at night are fixed at their cause (from Whiskey v0.1.2); shadows from street lights and other local lights are read correctly (VODKA #2806); particle effects and barriers on NVIDIA cards follow the console's order (VODKA v0.7.1).
- Windows no longer slows the game's threads down to save power on Intel processors with fast and efficient cores.
- Safer: the launcher's link to the running game uses a stronger key that never leaves your PC in a report, and the report screen says exactly what a report holds and where it goes.
- This update rebuilds the shader cache once. Play asks for it first: the game opens, builds the shaders and closes by itself (about 12 to 18 minutes on our PC), then you press Play.
- Tested: every launcher and layer automated test (layer 1,920, launcher 140); this layer in an 18-minute play session on our PC after its shader cache rebuild (RTX 4070 Ti SUPER, 16 GB: no errors, clean exit; smoother, with better lighting, reflections and shadows to the eye).
- Not tested yet: an 8 GB card, a processor other than our Intel Core i7-13700K, a side-by-side frame rate measurement against 2.7.0, and this version arriving through an update.

## 2.7.0

- 8 GB graphics cards: when the card runs short of memory, the layer gives back its own spare memory (heaps made ahead and idle scratch space), so more of the card is left for the game's textures. Cards with room keep everything, as before.
- A trainer in seven plain pages: Quick, Player, Weapons, Vehicles, Teleport, World and Camera. Weapons (116 in 14 types) and vehicles are picked by name, and rows that did nothing in the game are gone. ScriptHook VI is updated to v0.6.0.
- The F10 menu is controller-first throughout: on the keyboard only F10 opens it, the mouse and keyboard rows and the Menu style switch are gone, and the shoulder buttons and Back now work on every tab. The trainer's notes are translated into every menu language.
- Reports: card memory spilling into the PC's memory is no longer overstated early in a session.
- Setup recommends the Series S profile on every card, and no longer says Series X is for 16 GB cards and up.
- This update rebuilds the shader cache once. Play asks for it first: the game opens, builds the shaders and closes by itself (about 12 to 18 minutes on our PC last time), then you press Play.
- Tested: every launcher and layer automated test; this layer in a 15-minute play session on our PC after its shader cache rebuild (16 GB NVIDIA card: no errors, clean exit); the new trainer and F10 menu in an earlier session (cars spawned by pick, a weapon given by name, free camera).
- Not tested yet: the 8 GB memory change on a real 8 GB card (on a 16 GB card it stays idle), and this version arriving through an update.

## 2.6.3

- A new update button: the version in the top bar turns into "Update to …" when an update is ready, and one press downloads it. The Updates panel shows what the update brings, its size and one clear action, with no scrolling to reach it.
- After an update, the launcher greets you with what changed and confirms your settings were kept.
- The layer build choice is gone from the Play page. An experimental build still on disk can be removed, or you can go back to the stable one, from the Updates panel.
- A cleaner launcher throughout: the Settings, Logs, About and Setup pages are aligned at every window size, Streamer mode's options show only while it is on, Setup keeps one size on every step and shows the end of a long game path, and no scroll bar flashes up when you switch tabs.
- Launcher only: the layer is 2.6.2's, unchanged. No shader cache rebuild.
- Tested: every launcher automated test; every page checked at four window sizes for overlap, cut-off text and scrolling.
- Not tested yet: an update arriving and installing through the new button, and this version arriving through an update.

## 2.6.2

- Co-op: when you join a friend from far away, you are moved right beside them once. Everyone plays their own save, so before this a friend could start kilometres away, where the two of you could not see each other.
- Co-op: a friend who plays the same story character as you is now drawn as that character, not as a stranger. Set `story_copy = 0` in coop.ini to get the old stand-in back.
- Co-op fixes: a player who left no longer comes back as a nameless copy, a friend whose connection drops stops walking instead of walking on, damage is not applied across a loading screen or a character switch, and the Co-op page no longer shows an old error once the session is running.
- Reports now include co-op's own log, so a crash during a session can be traced on both PCs.
- No shader cache rebuild.
- Tested: every launcher and layer automated test; co-op's 573 network checks between two programs on one PC.
- Not tested yet: these co-op changes in the game, a second copy of a story character over a long session, and this version arriving through an update.

## 2.6.1

- Co-op fixes: a host whose game started before Tailscale was connected now starts listening by itself within 5 seconds, instead of staying at "Not listening" until the next start.
- The Co-op page has a Session password field: everyone in a session types the same one, or everyone leaves it empty. The host's invite carries it. Before, a password set by hand in coop.ini could not be seen on the page, and friends were turned away without knowing why.
- A clearer Co-op page: Play alone, Host a game and Join a friend, and the friend's PC chosen with one press from your tailnet.
- 8 GB graphics cards: with Automatic picture settings, a session that ran short of card memory makes the next start one step lighter (upscaler mode first, then frame generation off, then a lighter mode, then at most 1920x1080; textures are never touched). Two clean sessions in a row take a step back. A report now marks card memory spilling into the PC's memory as a warning when the game sat at its memory limit most of the time.
- No shader cache rebuild.
- Tested: every launcher and layer automated test; co-op's 562 network checks between two programs on one PC; the Co-op page in a browser with sample data.
- Not tested yet: co-op between two PCs, the host's retry in the game, the lighter steps on a real 8 GB card, and this version arriving through an update.

## 2.6.0

- Automatic picture settings: the launcher picks resolution, upscaler mode and frame generation for your graphics card's memory and your screen, and keeps them set before every start. A Sharper / Automatic / Smoother slider moves it one step either way, and any change you make yourself (in the launcher or in F10) switches it to Manual and keeps your settings.
- A simpler Settings page: five tabs (General, Picture, Overlay, Controller, Storage), streamer mode on the General tab, the overlay's readings as one grid, and quieter scroll bars.
- A reorganized F10 menu: Picture holds what most players change, Display the window, sync, blur and HUD, Overlay the performance panel, and the game's own graphics options sit in seven groups (lighting, shadows, reflections, textures, distance, detail, advanced). Every row shows its real value, such as Medium or High, instead of "Default", and the list opens on it; Reset row still hands a row back to the game.
- Co-op opens: play one world with up to three friends, each on their own PC, linked through Tailscale. Set it up on the launcher's Co-op page. Players, cars, clock and weather are shared; shooting and melee between players are not yet.
- 8 GB graphics cards: when the game's texture streaming is out of memory, its threads now wait briefly for memory to be freed instead of asking again millions of times a minute (from larp). Cards under 12 GB also log their memory use every 30 seconds, so a report shows where it went.
- Steadier play: saves are written in order off the game's thread, fewer stalls when textures stream in, streaming file reads retry a failed read, and many graphics fixes (all from larp and VODKA).
- Picture: sun shadows keep their fine detail, the Ultra reflection stripes are fixed, and reflection and global illumination quality changed in F10 take effect at the next start.
- A log mark (View + D-pad down) now also saves a picture of the frame.
- This update rebuilds the shader cache once. Play asks for it first: the game opens, builds the shaders and closes by itself (about 12 to 18 minutes on our PC), then you press Play.
- Tested: short play sessions of this layer without the 8 GB change, the new F10 menu and co-op on our PC (16 GB NVIDIA card, no errors, clean exits); every launcher and layer automated test; co-op's 562 network checks between two programs on one PC; the F10 menu's pages drawn by its own painter outside the game; the rebuild question on the launcher, and a start of this build through it that built every pipeline and closed by itself (no errors).
- Not tested yet: an 8 GB card, the 8 GB change in the game, the new F10 menu in the game, co-op in the game or between two PCs, Automatic settings saving and starting on a real install, and this version arriving through an update.

## 2.5.0

- One performance panel on `F9`: FPS only, Essentials or Expanded, with a marker on the frame graph where a hitch happened. Set its layout (Corner, Split, Strip), size, text, colour and readings in the launcher's new Settings > Overlay tab or in F10 > Performance.
- A cleaner launcher: Settings has a Storage tab that shows everything Neon VI keeps on your PC and cleans up old reports, the version menu says which layer build your next start runs, Play warns before a first shader build when the drive is too full, and the background stands still. If you chose an experimental build that is older than this release, Play goes back to the stable one. Co-op shows as coming soon and stays closed in this release.
- Streamer mode: with Clean game picture on, the log mark's ring no longer shows; with Hide personal info on, the trainer's notes and the classic menu name no folder of yours.
- The launcher and the F10 menu now share display mode, DualSense triggers, texture budget and console profile: a change in one shows in the other, and saving in the launcher no longer undoes a change made in F10.
- Uninstall copies your saves to Documents\Neon VI saves first, and removes nothing if that copy fails.
- Steadier textures: compaction no longer moves a texture the game may be reading (from our audit), and the card memory allocator finds free space faster (from larp).
- F10 fixes: the reset question no longer survives closing the menu, Undo on the shader heap row no longer asks for a size you never had, and the Report tab has its own note. A pad that drops out shows as disconnected again.
- Report and log fixes: hitch lines name what took the time, very long logs no longer make a report too big to send, and translations still in use are no longer cleared from the shader cache.
- No shader cache rebuild. Every release now carries the GPL text and the licences of the fonts, libraries and DLLs it ships.
- Tested: the panel's details, F9, F10 and streamer mode in the game on our PC (16 GB NVIDIA card, Series S profile); every launcher and layer automated test; the launcher's settings against a test package.
- Not tested yet: the Split and Strip layouts and text size in the game, the changes made after our last play session (shared settings, the fixes above, the launcher pages, the streamer fixes) in the game, co-op, an 8 GB card, and this version arriving through an update.

## 2.4.0

- Smoother play: the layer now sleeps until the graphics card is done instead of checking every millisecond, lets go of the texture lock sooner, and no longer holds processors with two core clusters (such as a Ryzen 9) to one cluster (all from larp).
- Steadier: more than 40 crash and hang fixes from larp in sound, saves, DirectStorage loading, the crash handler and the graphics layer. A console line that cannot be written no longer ends the game, and card memory growth recovers after a short out-of-memory moment.
- Textures: volume textures keep their whole mip chain (from larp), and texture compaction now counts every level of a texture.
- Intel processors: an AMD-only instruction the game uses is replaced by native code the first time it runs, instead of being emulated every time (from larp).
- Send a report works again for reports whose files named a folder: the report server refused those in 2.3.3.
- Launcher fixes: a network folder is refused as the game folder with the reason shown, report zips never overwrite each other, and the update check runs again after a failed download.
- Privacy: the programs no longer carry folder paths of the PC they were built on, and the ScriptHook VI core is built from exactly the source published beside it.
- No shader cache rebuild.
- Tested: a full play session on our PC (16 GB NVIDIA card, Series X profile): no errors, a clean exit, smoother frame rate. Three small safety fixes made after that session pass all automated tests (1,646 layer tests, the launcher's tests).
- Not tested yet: co-op, a different PC or graphics card, an 8 GB card, and this version arriving through an update.

## 2.3.3

- A new look for the launcher: a calm sunset waterfront behind the pages, with gentle motion that stops when Windows asks for reduced motion.
- Use the launcher with your controller: A selects, B goes back, LB and RB switch pages, the d-pad or left stick moves, the right stick scrolls. It pauses while the game runs.
- One Versions & updates menu at the top right: the launcher and layer versions, release notes, download progress and the restart button, on every page.
- Play opens on its Setup tab, with the profile comparison one tab over; after a crash, its buttons open the right tab of the Logs page.
- Settings show which edits are not saved yet and can undo them.
- Fixes: drafts, folder choices and the Co-op page no longer get overwritten by an older answer, and streamer mode now hides remembered folder paths too.
- Same layer as 2.3.2: no shader cache rebuild.
- Tested: every page and menu with sample data, keyboard and simulated controller navigation, and the update flow with sample data. Not tested yet: a real controller in the launcher, and this version installed through an update.

## 2.3.2

- Local-light shadows: the fix in the four shaders that smooth them is now really included. 2.3.1 went out with the old versions of those shaders by a packing mistake; everything else in 2.3.1 was in.
- The first start after this update remakes a small part of your shader cache once (about 90 pipelines on our test PC, a few seconds); the rest is kept.
- Tested: this exact layer and shader set is the one of our 35-minute session and three test starts (16 GB NVIDIA card, Series S profile, 1440p, DLSS quality, frame generation 2x, HDR on): no errors, the same frame rate as 2.3.0.
- Not tested yet: an 8 GB card.

## 2.3.1

- Smoother streaming while you drive: the game's textures are unpacked 1.7 to 3 times faster on the processor (from larp).
- Local-light shadows: a fix in the four shaders that smooth them (from larp). Not included by a packing mistake: it came in 2.3.2.
- Two smaller larp fixes: a faster memory check in the loader and a middle size for the card's scratch memory.
- No shader cache rebuild.
- Tested: a 35-minute session and three test starts on our PC (16 GB NVIDIA card, Series S profile, 1440p, DLSS quality, frame generation 2x, HDR on): no errors, the same frame rate as 2.3.0.
- Not tested yet: an 8 GB card.

## 2.3.0

- 8 GB cards (such as the RTX 5060): far fewer blurry textures. The texture pool now grows for a busy scene while the card has room, and textures are packed into fuller blocks of card memory so empty blocks go back. In an 8 GB setup on our test PC, refused texture loads fell from 138 million a minute to under 1 million, the card stayed inside its memory limit, and the frame rate did not drop.
- Cards with less than 10 GB: the game's shared render memory is kept on the card first, ahead of other data (from larp; larp measured an RTX 3070 Ti going from about 8 to 18-20 fps in a heavy scene).
- Less memory held: the layer hands unused memory back to Windows sooner, and the shader workers wait when Windows runs short of free memory.
- The log now explains frames longer than 65 ms and watches the session for problems, so a report shows more.
- The newest larp fixes: the title's memory pool gets its full size, a fix for language detection on some PCs, and a fix for long install paths.
- The F9 panel no longer shows its own compiling line; the compile card shows that.
- The launcher's updater is newer (Velopack 1.3).
- Your shader cache is kept: this update does not rebuild it.
- Not tested yet: a real 8 GB card (tested in an 8 GB setup on a 16 GB card); this update arriving through the launcher in an installed copy (the update path was tested with a stand-in).

## 2.2.0

- Send a problem report in one click: the launcher's Logs page (Send a report) or the new Report tab in the game's F10 menu. Pick what went wrong and press Send; your logs, settings and a short PC summary reach the Neon VI team and you get a number like NV-AB12CD to pass on. Nothing is sent unless you press Send.
- Mark a moment while you play: hold View and d-pad down for 1.5 seconds with the menu closed. The log notes it, so the team finds exactly what you saw. The game sees neither button.
- The log now notes the game's health every 10 seconds (frame rate, card memory, streaming, Windows memory), and the launcher keeps the logs of your last three starts.
- Windows page file too small for the game? Play's Windows row says so and its Set button sets the size the game needs (Windows asks for administrator rights; it takes effect after a restart of Windows).
- Intel processors: the game no longer trips over AMD-only wait instructions thousands of times a second, which frees processor time.
- NVIDIA cards: fixes dark 16x16 squares on sunlit ground with soft shadows on.
- The newest larp fixes: water and fog work bounded, the memory guard counts a growing page file, the frame cap holds after a live settings change, a DualSense trigger fix, cinematic bars on ultrawide screens. The shader build waits when Windows runs low on memory instead of running out.
- The first start after this update remakes a small part of your shader cache once (about 160 pipelines on our test PC); the rest is kept.
- Not tested yet: the Report tab, the marks and the health notes inside the game; the Set button changing a real PC's page file; any 8 GB card; this update arriving through the launcher.

## 2.1.2

- Cards with less than 10 GB (8 GB cards such as the RTX 5060): textures go into smaller blocks of card memory, so far less of it sits reserved and empty. This is aimed at the heavy frame drops once the card's memory is full, as in the robbery mission.
- When the card's memory runs over its limit, the log now says where it went, so a report shows the cause.
- The launcher can switch between the stable and an experimental layer build (the line under PLAY); none is published yet.
- Your shader cache is kept: this update does not rebuild it.

## 2.1.1

- The update panel keeps its buttons on screen: long release notes now scroll inside it instead of pushing Restart now below the window.
- The update panel shows up to 12 lines of notes instead of 6.
- Your shader cache is kept: this update does not rebuild it.
- Not tested yet: this update arriving through the launcher in an installed copy.

## 2.1.0

- A trainer in the Neon VI menu, on its own Trainer tab: story-mode cheats for the player, weapons, vehicle, spawning, teleport, time, weather and world, from ScriptHook VI. It starts locked behind a warning; holding A for two seconds copies your saves to a backup first (the newest five are kept) and unlocks it until the game closes. Rows say in plain words what they do and whether a change stays in your save or cannot be undone, and those that cannot be undone ask for a second press. The Game tab can hide the tab.
- New in the trainer: drive to the map waypoint by itself, tyres that never burst, bring the nearest free car, and reveal the map around you. All but the tyres are marked untested and stay locked until you allow experimental features.
- No more changes by accident: left and right on a row change nothing unless you hold LT, so a stray flick of the stick is harmless. A changes a setting. Rows you changed show what they were, and closing the menu after a change lists every change first, to keep or undo.
- The menu's tabs are now Picture, More graphics, Performance, Controller, Game, Menu and Trainer.
- Hold View (Create, Share) for one second to open or close the menu; a ring fills while you hold. A short press still opens the game's map, and the old two-button holds still work. The menu no longer has mouse and keyboard rows.
- Controller remappers that make a second copy of your controller no longer make buttons act twice: the copy is held at rest. Play shows which controller the last start used.
- Your shader cache is kept: this update does not rebuild it.
- To run the trainer, Neon VI now puts a `shvi` folder in your game folder at each start.
- Not tested yet: the new trainer features in the game, the update arriving through the launcher in an installed copy, and any card other than the RTX 4070 Ti SUPER.

## 2.0.0

- A new look for the whole launcher, the reason this release is 2.0. Every page is split into a calm dark half on the left and its details on the right. Play shows your setup at a glance, and an "S vs X" tab compares the two console profiles: card memory, the eight picture settings Series X raises, and rough frame rates from a test PC.
- Settings explain themselves: point at a setting and the box on the left says what it does, with an example worked out from your own values.
- A new Controller tab in Settings shows how to open the Neon VI menu in the game on Xbox, PS5, PS4 and other controllers, and what each button does in it. The DualSense trigger switch moved there.
- Logs shows how the last session ended, and the cause and fix for known error codes. About lists your card and driver.
- Play checks Windows for you: the page file, hardware GPU scheduling, and controller remappers that can make buttons act twice.
- Flat, hard-edged rectangles of sky no longer appear at the bottom of the screen when the camera tilts down, in every DLSS, FSR and scaled mode. The cause was in how the game draws clouds on frames of open sky; Neon VI now corrects it.
- The helpers that build shaders are no longer slowed by Windows' power saving.
- Your shader cache is kept. Only the one cloud shader that changed is built again, at the first start.
- Not tested yet: this update arriving through the launcher's own update in an installed copy, and any card other than the RTX 4070 Ti SUPER.

## 0.1.8

- Vehicles and other objects no longer flash black or turn odd colours on NVIDIA cards. The fix comes from the larp project's latest code: on NVIDIA, some shaders were handed an earlier object's data. Seen fixed in a short test on an RTX 4070 Ti SUPER.
- More from larp's latest code: the tiled shadow shaders are now translated exactly on NVIDIA and Intel cards, DLSS frame generation switches itself off cleanly when the driver refuses it, and several crash guards were added. The first shader build no longer compiles the same shader twice.
- **This update rebuilds your shader cache.** The first start after it shows the "Compiling pipelines" build again and holds the controller until it is done: about 18 minutes on an i7-13700K. If you close the game during it, the next start carries on where it stopped. Later starts are as fast as before.
- From this version on, a shader fix rebuilds only the shaders it changes, not the whole cache.
- Not tested yet: more than a few minutes of play on this version, and any card other than the RTX 4070 Ti SUPER.

## 0.1.7

- A housekeeping release. One internal option that measurements showed does nothing (`NEONVI_PRESENT_WAIT_MS`) is removed. Nothing changes in how the game runs or looks.
- Your shader cache is kept: this update does not rebuild it.

## 0.1.6

- A little less processor work in every frame on Intel processors: a memory-clearing step of the game used an instruction only AMD processors have, and Neon VI had to step in about 1,600 times a frame to stand in for it. That step now runs as ordinary code. Corrected after release: the first measurement on one PC read about 0.4 ms a frame at the lowest DLSS setting, but a longer measurement on the same PC showed no change in frame time (20.15 ms with it, 20.16 ms without). Expect no visible gain from it. AMD processors are left exactly as they were.
- Your shader cache is kept: this update does not rebuild it.

## 0.1.5

- Streamer mode: the "Compiling pipelines" box at the top of the picture now stays off too while the clean picture is on. It comes back when you turn that part off.
- Your shader cache is kept: this update does not rebuild it.

## 0.1.4

- Changing the upscaler in the F10 menu no longer leaves the game slow for ten seconds: it now costs one long frame.
- The game window is named "Neon VI" and keeps that name, so OBS and other capture programs find it again at every start.
- A change aimed at OBS Game Capture showing a black picture when frame generation is off. It is not confirmed on an affected PC yet. If Game Capture stays black, run OBS as administrator, or use Window Capture with the method "Windows 10 (1903 and up)".
- The launcher no longer writes defaults over a settings file it could not read: it says which file could not be read.
- A graphics card without DirectX ray tracing gets a plain message instead of an unknown error (exit code 78).
- The game's log names the release it was built as, which makes bug reports easier to place.
- Your shader cache is kept: this update does not rebuild it.

## 0.1.3

- Streamer mode, for streaming and recording: one switch that hides your Windows user name and game folder, keeps the performance overlay and the start-up tips off the picture, and holds the game at a steady 30 frames (60 on screen with frame generation 2x). Each of the three parts has its own switch.
- Turn it on in Settings, Streamer before a start, or in the game with F10, Start options. The Play page shows when it is on.
- Taken from upstream LarpCity v1.3.0: a fix for the game closing after long play, frame generation gets the game's camera again, and game archives are read with one file handle per worker.
- Changes to how streamed game data is copied to the graphics card, aimed at stutter while driving. Their effect is not proven by measurement yet.
- The game's log now starts with the build, your system and your graphics card, which makes bug reports easier to read.
- Your shader cache is kept: this update does not rebuild it.

## 0.1.2

- A first start picks picture settings for your screen and graphics card instead of the game's own 1080p at 30 fps.
- Settings, Picture has four presets: Quality, Balanced, Smooth and Performance, with the one recommended for your PC marked.
- The controller no longer keeps vibrating while the game builds shaders on its first loading screen.
- A few more frames and much more even ones: the frame pacer is the newer one (measured on an RTX 4070 Ti SUPER at 1440p with frame generation 2x: 34.6 real fps where 0.1.1 gave 31.8 in the same scene), and with frame generation the two pictures of a frame come evenly spaced.
- Entering the world stalls for a shorter moment.
- The Play screen says that a first start builds the shaders in two parts.
- The shader cache cleans up after itself: files left behind by older versions and older graphics drivers are removed after two weeks without use.

## 0.1.1

- Settings has a Shaders tab: see what the shader cache holds, rebuild the shaders in one run that closes by itself, or reset the cache.
- The Play screen warns before a first start when the disk is too full for the shader cache.
- PlayStation button icons also show when the controller is switched on after the game has started.
- The performance overlay no longer repeats the pipeline count that the compile card shows.
- The game folder is found by itself on a first run, and a folder dropped on the window or a pasted path is taken.
- Series S is the default profile.
- Uninstall on the About page.

## 0.1.0

The first public release.

- Neon VI Launcher: guided setup, Play and Stop, picture settings, logs with one-click export.
- Updates inside the launcher, never installed while the game is running.
- Two console profiles: Series S and Series X.
- DLSS and FSR upscaling, and frame generation.
- The Neon VI menu in the game on F10 and the performance overlay on F9.
- Xbox and PlayStation controllers.
