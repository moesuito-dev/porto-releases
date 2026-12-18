# What Porto does

Porto runs the game on free software by other people, under GPL-3.0-or-later, and most of the work of running it is theirs: see [what is not ours](#what-is-not-ours) and the [credits](README.md#credits). This page lists what Porto adds or changes, and what each part gives you.

Where a part is not ours, its text says that it comes from the software Porto builds on.

| What | In one line | Since | On by default? |
|---|---|---|---|
| [Launcher](#a-launcher) | Set-up, Play, settings and logs in one window | 0.1.0 | Yes |
| [First settings](#first-settings-before-the-first-start) | Chosen for your PC before the game opens | 0.1.0 | Yes |
| [Updates](#updates-in-the-launcher) | Found by the launcher, installed when you press Update | 0.1.0 | Yes |
| [Old shaders cleared](#old-shaders-are-cleared) | Frees the space of shaders no version uses any more | 0.1.1 | Yes |
| [New card or new PC](#new-card-or-new-pc) | The launcher offers the best settings again when your hardware changed | 0.1.5 | Yes |
| [Next-start options](#options-for-the-next-start-in-the-launcher) | Language, HDR, the weather fix, streaming and more, in the launcher | 0.1.5 | Yes |
| [Resolution that fits](#a-resolution-that-fits-the-desktop) | The game does not open larger than your Windows desktop | 0.1.6 | Yes |
| [Skip the opening film](#skip-the-opening-film) | The game starts without its opening film | 0.1.4 | No |
| [First entry on AMD](#first-entry-into-the-world-on-amd) | A step that avoids one way the card can stop | 0.1.0 | Yes, AMD only |
| [Second data cache](#a-second-cache-of-unpacked-data) | Keeps more unpacked game data on the disk | 0.1.0 | Yes |
| [Less processor work per frame](#less-processor-work-per-frame) | Six optimizations from the software Porto builds on | 0.1.0 | Yes |
| [Less card work on NVIDIA](#less-card-work-on-nvidia) | Three changes to how the card's memory is used, and a lighter DLSS on RTX 20 and 30 | 0.1.6 | Yes, NVIDIA only |
| [Saves on a hard disk](#saves-on-a-hard-disk) | The game does not wait for the disk to write a save | 0.1.1 | Yes, hard disks only |
| [Small cards](#small-cards) | Keeps textures from going missing for lack of memory | 0.1.1 | Yes, cards under 10 GB |
| [Autosaves on small cards](#autosaves-on-small-cards) | The card's memory and the PC's are counted apart | 0.1.2 | Yes, cards under 10 GB |
| [Room for a load](#room-for-a-load-on-small-cards) | The game no longer closes when a load needs more memory | 0.1.2 | Yes, cards under 10 GB |
| [Fewer freezes on new effects](#fewer-freezes-on-new-effects) | The game does not wait for most new effects to get ready | 0.1.2 | No, since 0.1.5; in Experimental |
| [One restart on 16 GB PCs](#one-restart-instead-of-a-crash-on-16-gb-pcs) | The game is reopened once, by itself, when memory is about to run out | 0.1.5 | Yes |
| [Experimental menu](#the-experimental-menu) | Features that are in Porto but not proven yet, off until you turn them on | 0.1.5 | No |
| [Intel processors](#intel-processors) | The instructions they lack are replaced once | 0.1.2 | Yes, where they are missing |
| [A game file that cannot be opened](#a-game-file-that-cannot-be-opened) | Said at the start, by name | 0.1.2 | Yes |
| [When the card stops](#when-the-card-stops) | The log says where the card stood | 0.1.2 | Yes |
| [A record of failures](#a-record-of-failures) | A small file says what the card was doing when something failed | 0.1.3 | Yes |
| [Ray-tracing memory](#ray-tracing-memory-is-held-longer) | Not given back while the card may still need it | 0.1.3 | Yes |
| [Freed buffers](#freed-buffers) | What the card is still using is not cleared | 0.1.3 | Yes |
| [Controllers](#controllers-side-by-side) | Every kind of controller read at the same time, each one once | 0.1.3 | Yes |
| [V-Sync](#v-sync) | One option that fits your display and your FPS limit | 0.1.3 | No |
| [DLSS frame generation](#dlss-frame-generation-on-nvidia) | NVIDIA's own generator on RTX 40 and 50, and on RTX 30 through DLSS INT8 | 0.1.4 | Yes, NVIDIA only, when frame generation is on |
| [AMD's pacing on RX 9000](#fsr-frame-generation-paced-by-amd-on-rx-9000) | FSR 4 frame generation shown and paced by AMD's driver | 0.1.4 | Yes, RX 9000 only |
| [Intel XeSS](#intel-xess) | XeSS upscaling and XeSS frame generation, on any card that runs them | 0.1.4 | No, a choice |
| [Interface on generated frames](#interface-on-generated-frames) | The HUD, map and menus reach the frame generator apart from the picture | 0.1.5 | Yes, DLSS and XeSS frame generation |
| [Frame generation timing](#timing-of-generated-frames) | Every generated frame waits for its own moment | 0.1.0 | Yes |
| [FPS limit](#the-fps-limit-counts-generated-frames) | Counts generated frames too | 0.1.0 | Yes |
| [Fast turns and fast driving](#fast-turns-and-fast-driving) | Skips generated frames that would smear | 0.1.0 | No, in Experimental since 0.1.5 |
| [Tighter isolation](#tighter-isolation) | No HTTP at all, and the game never sees your PC's name | 0.1.0 | Yes |
| [Mods](#mods-are-off) | Not loaded unless you ask | 0.1.0 | Yes |
| [Porto page in F10](#the-porto-page-in-f10) | Porto's own options in one place, with the untested rows and developer controls removed | 0.1.0 | Yes |
| [Performance panel size](#the-performance-panels-size) | The larger F9 panel can be resized too | 0.1.0 | Only if you change the size |
| [Native rendering](#native-rendering-experimental) | Part of the frame drawn by Porto's own code | 0.1.0 | No, a work in progress |

## Launcher and set-up

### A launcher

You choose the game's folder in a window and press Play.

The launcher can copy the saves of an earlier compatible install. Porto always makes its own cache: from 0.1.1 it no longer uses another program's. On NVIDIA cards, the set-up also makes the one driver change the game needs, and Windows asks you first. **Save logs** makes one file small enough for Discord.

### First settings before the first start

Porto chooses quality, resolution, upscaler, textures and FPS limit from your card, memory, processor and screen. It is an estimate, not a benchmark.

### Updates in the launcher

The launcher looks for a new version when it opens, and checks the size and SHA-256 of what it downloads.

### Old shaders are cleared

*From 0.1.1.* When a version translates shaders in a new way, the old ones are of no more use. The launcher deletes them.

### New card or new PC

*From 0.1.5.* At every start the launcher notices if the graphics card, the memory or the processor changed, and offers **Best for this PC** again. Nothing changes unless you choose it.

### Options for the next start in the launcher

*From 0.1.5.* Language, HDR, the weather fix, streaming and card limits, DualSense, the performance panel and more are now in the launcher's Settings. They take effect at the next start.

### A resolution that fits the desktop

*From 0.1.6.* A game larger than the monitor, such as 4K on a 1440p screen, could lose FreeSync or G-SYNC and get an uneven frame time. The launcher opens it at the largest size that fits the Windows desktop, says so under the option, and keeps your choice saved. For AMD VSR or NVIDIA DSR, raise the Windows resolution first. It has not been tried on ultrawide or vertical monitors yet.

### Skip the opening film

*From 0.1.4.* An option in the launcher's Settings, off by default. When it is on, the game starts without its opening film. Other videos still play.

## Stability and performance

### First entry into the world on AMD

An AMD card could stop the first time the world loaded after a new install. Porto now builds a few hundred ray tracing structures of its own before the game takes your input, so that the driver does its first-time work there.

In our tests on an RX 9070 XT, the card stopped in 6 of 7 such first entries without this step, and in none of 3 with it. On an RX 9060 XT, it did not stop in either of the 2 entries with it. The step took about 6 to 11 seconds on the first start.

We don't know for certain why it works, and it does not cover everything: some players still report cards that stop with it on.

### A second cache of unpacked data

The software Porto builds on keeps one kind of unpacked game data on the disk. Porto also keeps a second kind, which would otherwise be unpacked every time.

On one PC (RX 9060 XT, Ryzen 7 5700X), getting from the start to the world took 40.7 to 42.2 seconds with it and 46.3 to 51.5 without. On a second PC the difference was within noise. The frame rate did not change on either. These runs were on an older version of the software Porto builds on.

It took 9 to 11 GB in our tests, and the first load fills it. From 0.1.1 it writes slowly while you play, takes 16 GB at most, and stops when the drive has less than 15 GB free. The first kind stops at 32 GB.

### Less processor work per frame

These are six optimizations from the software Porto builds on, written by one of its contributors and not by us. They were proposed there and not taken in, apart from its own version of one part.

On an RX 9060 XT at 1440p, the time to prepare each frame went from 3.7 to 2.5 ms. **The frame rate did not change beyond noise.** This was measured on an older version, and not again since.

### Less card work on NVIDIA

*From 0.1.6.* Small pieces of game data share larger blocks of the card's memory, one large area of the game is written straight to the card, and images the game throws away are cleared instead of overwritten. On an RTX 3060 Laptop, in one scene, the frame rate went from 19.8 to 21.1. On an RX 9060 XT the difference was within noise, so on AMD they are off and wait in [Experimental](#the-experimental-menu).

RTX 20 and 30 cards also get the DLSS model that costs them less: on the same RTX 3060, about 1.5 ms per frame instead of 3.

### Saves on a hard disk

The game writes its autosave about once a minute and waits for it. On a hard disk that was a freeze of 0.2 to 0.35 seconds each time. Porto keeps the save in memory and writes it on a thread of its own, in order, with the same care for a write that fails. In a 5-minute test on a hard disk there were 3 such freezes without it and none with it. SSDs did not have the problem, and nothing changes there.

### Small cards

On cards under 10 GB the game ran out of its texture memory: roads, faces and lights went missing, and on one RTX 3050 6 GB it closed seconds after the world loaded. The fix is from the software Porto builds on. Porto took it early, and uses it for these cards only. It can cost some frame rate: on another RTX 3050 the median went from 22 to 19 FPS.

### Autosaves on small cards

*From 0.1.2.* The game keeps one sum of its streamed memory, as on the console, where the card's memory and the PC's are one. On a PC about a third of it is in the PC's memory only, yet the lower limit for small cards counted it as the card's. With little room left, an autosave could wait and then be skipped without a word.

Porto now counts the two apart, each against a limit of its own: the card's is 1,600 MB, in place of one limit of 2,400 MB of which about 1,590 MB were on the card. On a laptop RTX 3060 6 GB, there were 3 autosaves in 4 minutes with it and none without. On that laptop, whether it costs frame rate is not proven yet. If an autosave is ever skipped, the log now says so.

A limit you set by hand, and cards of 10 GB and more, stay as they were.

### Room for a load on small cards

*From 0.1.2.* In a loading pause the game needs a set of things in memory at once. On a small card the lowered limit could not hold them, and the game closed itself, after hours of play or in some missions. Porto now raises the limit for that wait, never past the game's own, and brings it back down 5 seconds after.

On a laptop RTX 3060 6 GB with the limit made small on purpose, the world loaded in none of 2 starts without it and in 4 of 5 with it. It has not been shown in normal play. While the limit is up, a 6 GB card can go past its memory, with slow frames for some seconds.

### Fewer freezes on new effects

*From 0.1.2.* The first time something new is drawn, such as an effect, the card has to get it ready, and the game would wait for that: a freeze. Porto draws the frame without it and shows it once it is ready, so something may appear a moment late. Some things still wait, because leaving them out would look wrong, so some freezes remain, on hair and some lights for example.

With the preparation made 300 ms slower on purpose, 99% of frames took less than 99 ms on a street, against 360 ms without it, and less than 65 ms on a balcony, against 319. That is not normal play, and a real first session has not been measured. In one warm run each, the frame rate was the same: 25.5 FPS off, 25.9 on.

Since 0.1.5 it is off by default and is switched on in [Experimental](#the-experimental-menu). If you have it on and notice things appearing late, turn it off there. It takes effect at the next start.

### One restart instead of a crash on 16 GB PCs

*From 0.1.5.* When the first start prepares shaders for a long time and Windows is about to run out of memory for the game, Porto closes the game and opens it again once, by itself, to give the memory back, and then goes on. The launcher also tells you when Windows' page file is too small for the game, and what to change; it changes nothing in Windows by itself. A long first preparation now shows about how many minutes are left.

**It is not tested yet on a real 16 GB PC.** If it happens to you, please send us your logs.

### The Experimental menu

*From 0.1.5.* Settings, Experimental in the launcher holds features that are already in Porto but not proven yet. All are off until you turn them on, and they take effect at the next start:

- fewer freezes on new effects (it was on by default before 0.1.5);
- the two frame generation fixes for fast turns and fast driving;
- the native render switch.
- from 0.1.6, nine more: for full cards, for PCs with little memory or few cores, for file reads and for AMD cards.

After an update the launcher offers them once, and "Not now" is the default. If the game fails while one of them is on, the launcher says it may be the cause and offers to turn them off. **If you try them, please play a few sessions and then send us your logs:** that is how we learn whether they work.

### Intel processors

*From 0.1.2.* The game uses some processor instructions that Intel processors do not have. Standing in for each of them every time it runs is slow. Porto replaces each place once, the first time, so the game then runs it without help.

Both parts, the first for the waiting instructions and the second for one more, are from the software Porto builds on. Porto took them early and turned the second one on where it is needed.

On an i7-11800H, the times the game stopped for a missing instruction went from 22,000 to 29,000 a second to 900 to 2,100. How much faster the game gets is not proven: between nothing and 7% there. Processors that have the instructions, such as every Ryzen, are not changed.

*From 0.1.3,* the second part changes only the game's own code. Before, it could also change a place outside it. A place it has to leave alone is remembered, so Porto does not look at it again each time. This guard is by [LightzzN0C0DE](https://github.com/LightzzN0C0DE).

### A game file that cannot be opened

*From 0.1.2.* When Windows does not let a game file be opened, for example while an antivirus checks it, going on without it can crash the game later. Porto tries again for about 3 seconds, then stops at the start and says which file and Windows' own error. A file that is not there gets a warning with its path.

### When the card stops

*From 0.1.2.* When the card stops, or the game freezes for a long time, the log now says how far each of the card's queues had got and what the stopped one was working on. With an extra check, which the launcher turns on for the five starts after a lost card, it also says which of the game's memory a faulting address belongs to. It fixes nothing by itself: it is there for the AMD cards that still stop, so that the next log tells us more. Please send those logs.

### A record of failures

*From 0.1.3.* Porto keeps the last seconds of what it sent to the card in memory, 3 MB of it. When the card stops, the game freezes or it crashes, Porto writes that to a small file beside the log. At a later start the launcher adds what Windows recorded around that time, such as a driver that was reset.

The file has numbers, the names of your card and its driver, and Porto's version: nothing personal, and nothing of the game's. Nothing leaves your PC by itself. The file goes in the ZIP that **Save logs** makes, and you choose to send it. It fixes nothing: it lets us see the cause the first time, without asking you to make it happen again. A PC that turns itself off leaves no such file, only what Windows recorded.

### Ray-tracing memory is held longer

*From 0.1.3.* The game is expected to give ray-tracing memory back only once the card is done with it. We counted, and the game breaks that rule: 569 to 597 times a run on an RX 9060 XT, all as the world appears. Porto now keeps that memory until the card has finished.

We have not shown that this is why some AMD cards stop, so that may still happen. On the RX 9060 XT at 4K, the frame rate did not change beyond noise: 31.6 and 31.4 FPS with it, 30.5 and 31.6 without.

### Freed buffers

*From 0.1.3.* When the game freed a buffer, its entry in the card's list could be cleared while the card was still using it. Now it stays until the card is done. The fix is from the software Porto builds on, and Porto took it early. As above, we have not shown that this is why some cards stop.

## Controllers and display

### Controllers side by side

*From 0.1.3.* Porto reads controllers in three ways at once. The readers are from the software Porto builds on and from the SDL library; using them together, so that a DualSense keeps its adaptive triggers, light bar and touchpad, is ours:

- Xbox controllers, and any in Xbox mode, as before;
- DualSense, DualSense Edge and DualShock 4, with all they have;
- the others, such as Switch Pro, 8BitDo in its other modes and generic ones, through SDL.

Each controller reaches the game once. If a program such as DS4Windows, BetterJoy or Steam Input imitates an Xbox controller, only that one is used while it is connected. Porto also changes how a DualSense rumbles, so that its finer vibration can work and newer ones do not always rumble at full strength.

**We have not yet tried this on physical PlayStation, Switch or generic controllers.** Please tell us how yours does.

### V-Sync

*From 0.1.3.* An option in the launcher and on the Porto page of F10, off by default. It stops the picture from tearing. From your display's refresh rate and the FPS limit, Porto works out how many refreshes each picture stays: with a limit of 30, that is 2 on a 60 Hz display and 4 on a 120 Hz one. The older "Sync interval" setting does not do this: it only changes the frame rate, and only without a limit.

The pace is even while your PC reaches the limit and the limit divides the refresh. F10 tells you when it does not, and which limits do. On a 60 Hz laptop, in the game's menu with a limit of 30, every picture stayed exactly 2 refreshes. A street held at 30 has not been measured.

Controls answer a little later: in that menu a picture took about 7 ms to reach the screen, against 1.5 to 3 ms without it. It does not work with NVIDIA Streamline's frame generation. It is built on work by [GabrielAndrade419](https://github.com/GabrielAndrade419).

## Frame generation

The generators are not ours. FSR's comes with the software Porto builds on; DLSS's and XeSS's are NVIDIA's and Intel's, and Porto connects them to the game, in part with code from other free software. Porto also changes when their frames are shown.

### DLSS frame generation on NVIDIA

*From 0.1.4.* On RTX 40 and 50 cards, Porto uses NVIDIA's own frame generation, through NVIDIA Streamline, with more than one generated frame per picture where the card allows it. NVIDIA leaves RTX 30 cards out; on them it runs through DLSS INT8, which comes in the package. On RTX 20 cards it has not been tried.

It is chosen by itself when frame generation is on as the game starts. If you turn frame generation on in F10 while playing, Porto asks you to restart the game once. Other cards keep FSR frame generation. You can turn it off in F10, Frames, Generation.

**It is new and we have tried it on few cards.** Please tell us how yours does.

### FSR frame generation paced by AMD on RX 9000

*From 0.1.4.* With FSR 4 frame generation, AMD's own swap chain and driver now show and pace the generated frames, instead of Porto's timing below. This needs a card for which AMD offers FSR 4 frame generation: today, the RX 9000 series. Older AMD cards keep the pacing they had.

On an RX 9060 XT, in a first comparison, the slowest 1% of frames went from 26.9 to 21.4 ms. It is on by itself; F10, Frames, Generation lets you go back to Porto's pacing, at the next start.

### Intel XeSS

*From 0.1.4.* XeSS upscaling and XeSS frame generation are choices in the launcher and in F10, on any card that runs them. Intel's files come in the package. Neither is picked by itself. XeSS frame generation chosen while playing takes effect at the next start. This work is by [PedroHRamos](https://github.com/PedroHRamos) and [LightzzN0C0DE](https://github.com/LightzzN0C0DE), in part from other free software.

### Interface on generated frames

*From 0.1.5.* With DLSS frame generation and XeSS frame generation, the HUD, the map and the menus could look doubled or smeared in the generated pictures. Porto now gives the interface to the frame generator apart from the picture, so it stays sharp. FSR frame generation was already clean and works as before.

### Timing of generated frames

Porto gives every generated frame its own moment, the first one too, and takes the pace from the last nine frames, hitches left out.

In our test with FSR 2x on an RX 9060 XT and a 120 Hz screen, the frame rate and the spacing on the screen did not change clearly. It has not been measured on NVIDIA or with a variable refresh rate.

### The FPS limit counts generated frames

With a limit of 60 and 2x, Porto shows at most 60 frames, 30 of them the game's own. This leaves time to show every generated frame. The cost is that a PC that could make more than 30 of its own won't, unless you raise the limit.

### Fast turns and fast driving

At a low frame rate, generated frames can smear when the camera turns fast, or double the edges of the car at speed. Two options in F10 skip the generated frame in those moments. The driving one leaves no generated frames above about 50 km/h, if the game runs at 30. Both were tested with FSR on an RX 9070 XT.

## Privacy and safety

### Tighter isolation

The software Porto builds on already keeps the game away from the internet, and we found nothing in it that sends data. Porto closes what was left: HTTP requests fail even inside your PC, and the game gets a made-up name instead of your PC's. The code of a developer tool that could open a connection, already off, is gone.

### Mods are off

Porto does not load the mods in a `mods` folder by itself. The launcher has no option for them; they need a switch set by hand, outside the launcher.

## Menus

### The Porto page in F10

Porto's own options have a page of their own in the F10 menu. They take effect at the next start.

*From 0.1.5,* the untested rows and the developer controls are gone from F10; your saved choices stay. AMD Anti-Lag 2 had two rows and now has one, under Picture, and your choice is moved there when you update. DittoSR and MVFG were removed: if one was chosen, Porto uses the default instead, and you can pick DLSS, FSR or XeSS in the launcher or in F10.

### The performance panel's size

The panel size setting changes the larger F9 panel too, not only the small one.

## Native rendering, experimental

*From 0.1.4,* its switch in the launcher says WIP instead of BETA, because it is still being built. *From 0.1.5,* the switch is in Settings, Experimental.

The game's graphics commands go through a translation, which is from the software Porto builds on. With **Native render** on, Porto sends part of them to the card with its own code. Each part went in only after the calls we sampled gave the same result as the translation's, byte for byte.

**It is not faster today.** On an RX 9060 XT, in single runs, it handled 30 to 41% of the drawing commands. The frame rate went from no clear change with Series X quality to about 6% lower with Series S quality. Turn it on only if you are curious.

## What is not ours

Almost everything else comes from the software Porto builds on, and is the work of its authors: running the game, the shaders, ray tracing, the upscalers and frame generators, sound, most of the controls, saves and most of the F10 menu. `NOTICE.txt` in every download names it, and from 0.1.4 `CREDITS.txt` names everyone whose work is in Porto.

Porto has one Windows build for every card, and no build for Linux. It does not look for OptiScaler by itself, and uses MFG Unlocker only if you place it in its folder yourself.

## How this file is kept

Each new version adds here what it brings. What Porto no longer does leaves.
