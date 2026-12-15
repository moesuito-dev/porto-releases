# What Porto does that larp does not

Porto is a fork of [larp](https://github.com/larpcity/larp) (LarpCity), by [gamingwithhomie](https://github.com/gamingwithhomie) and contributors, with its own launcher. larp comes from VIctory, by Marvisak and contributors. Porto owes these two projects most of what it is. All three are under GPL-3.0-or-later.

This page lists only the differences, compared with **larp 1.3.1**. The people behind larp, VIctory and Porto are in the [credits](README.md#credits).

| What | In one line | Since | On by default? |
|---|---|---|---|
| [Launcher](#a-launcher) | Set-up, Play, settings and logs in one window | 0.1.0 | Yes |
| [First settings](#first-settings-before-the-first-start) | Chosen for your PC before the game opens | 0.1.0 | Yes |
| [Updates](#updates-in-the-launcher) | Found by the launcher, installed when you press Update | 0.1.0 | Yes |
| [Old shaders cleared](#old-shaders-are-cleared) | Frees the space of shaders no version uses any more | 0.1.1 | Yes |
| [First entry on AMD](#first-entry-into-the-world-on-amd) | A step that avoids one way the card can stop | 0.1.0 | Yes, AMD only |
| [Second data cache](#a-second-cache-of-unpacked-data) | Keeps more unpacked game data on the disk | 0.1.0 | Yes |
| [Less processor work per frame](#less-processor-work-per-frame) | Six optimizations from a larp pull request that was not merged | 0.1.0 | Yes |
| [Saves on a hard disk](#saves-on-a-hard-disk) | The game does not wait for the disk to write a save | 0.1.1 | Yes, hard disks only |
| [Small cards](#small-cards) | A fix larp made after 1.3.1, brought early | 0.1.1 | Yes, cards under 10 GB |
| [Autosaves on small cards](#autosaves-on-small-cards) | The card's memory and the PC's are counted apart | 0.1.2 | Yes, cards under 10 GB |
| [Room for a load](#room-for-a-load-on-small-cards) | The game no longer closes when a load needs more memory | 0.1.2 | Yes, cards under 10 GB |
| [Fewer freezes on new effects](#fewer-freezes-on-new-effects) | The game does not wait for most new effects to get ready | 0.1.2 | Yes, with a switch in F10 |
| [Intel processors](#intel-processors) | The instructions they lack are replaced once | 0.1.2 | Yes, where they are missing |
| [A game file that cannot be opened](#a-game-file-that-cannot-be-opened) | Said at the start, by name | 0.1.2 | Yes |
| [When the card stops](#when-the-card-stops) | The log says where the card stood | 0.1.2 | Yes |
| [A record of failures](#a-record-of-failures) | A small file says what the card was doing when something failed | 0.1.3 | Yes |
| [Ray-tracing memory](#ray-tracing-memory-is-held-longer) | Not given back while the card may still need it | 0.1.3 | Yes |
| [Freed buffers](#freed-buffers) | A fix larp made after 1.3.1, brought early | 0.1.3 | Yes |
| [Controllers](#controllers-side-by-side) | Every kind of controller read at the same time, each one once | 0.1.3 | Yes |
| [V-Sync](#v-sync) | One option that fits your display and your FPS limit | 0.1.3 | No |
| [Frame generation timing](#timing-of-generated-frames) | Every generated frame waits for its own moment | 0.1.0 | Yes |
| [FPS limit](#the-fps-limit-counts-generated-frames) | Counts generated frames too | 0.1.0 | Yes |
| [Fast turns and fast driving](#fast-turns-and-fast-driving) | Skips generated frames that would smear | 0.1.0 | No |
| [Tighter isolation](#tighter-isolation) | No HTTP at all, and the game never sees your PC's name | 0.1.0 | Yes |
| [Mods](#mods-are-off) | Not loaded unless you ask | 0.1.0 | Yes |
| [Porto page in F10](#the-porto-page-in-f10) | Porto's own options in one place | 0.1.0 | Yes |
| [Performance panel size](#the-performance-panels-size) | The larger F9 panel can be resized too | 0.1.0 | Only if you change the size |
| [Native rendering](#native-rendering-experimental) | Part of the frame drawn by Porto's own code | 0.1.0 | No, experimental |

## Launcher and set-up

### A launcher

You choose the game's folder in a window and press Play. larp is a folder with command files, and you set it up with them.

The launcher can copy the saves of an earlier larp. Porto always makes its own cache: from 0.1.1 it no longer uses another program's. On NVIDIA cards, the set-up also makes the one driver change the game needs, and Windows asks you first. In larp you start that change yourself. **Save logs** makes one file small enough for Discord. larp makes a similar file with a command.

### First settings before the first start

Porto chooses quality, resolution, upscaler, textures and FPS limit from your card, memory, processor and screen. It is an estimate, not a benchmark. larp has recommended settings too: on a new install its F10 menu offers them once the game is open.

### Updates in the launcher

The launcher looks for a new version when it opens, and checks the size and SHA-256 of what it downloads. With larp, you download a zip and extract it.

### Old shaders are cleared

*From 0.1.1.* When a version translates shaders in a new way, the old ones are of no more use. The launcher deletes them. larp leaves them on the disk.

## Stability and performance

### First entry into the world on AMD

An AMD card could stop the first time the world loaded after a new install. Porto now builds a few hundred ray tracing structures of its own before the game takes your input, so that the driver does its first-time work there.

In our tests on an RX 9070 XT, the card stopped in 6 of 7 such first entries without this step, and in none of 3 with it. On an RX 9060 XT, it did not stop in either of the 2 entries with it. The step took about 6 to 11 seconds on the first start.

We don't know for certain why it works, and it does not cover everything: some players still report cards that stop with it on.

### A second cache of unpacked data

larp keeps one kind of unpacked game data on the disk. Porto also keeps a second kind, which larp unpacks every time.

On one PC (RX 9060 XT, Ryzen 7 5700X), getting from the start to the world took 40.7 to 42.2 seconds with it and 46.3 to 51.5 without. On a second PC the difference was within noise. The frame rate did not change on either. These runs were on an older larp base.

It took 9 to 11 GB in our tests, and the first load fills it. From 0.1.1 it writes slowly while you play, takes 16 GB at most, and stops when the drive has less than 15 GB free. larp's own cache may grow to 256 GB in larp, and stops at 32 GB in Porto.

### Less processor work per frame

These are six optimizations by [kirksw](https://github.com/kirksw), from [larpcity/larp#424](https://github.com/larpcity/larp/pull/424). larp closed it without merging it, and 1.3.1 has its own version of one part.

On an RX 9060 XT at 1440p, the time to prepare each frame went from 3.7 to 2.5 ms. **The frame rate did not change beyond noise.** This was measured on larp 1.1.6, and not again since.

### Saves on a hard disk

The game writes its autosave about once a minute and waits for it. On a hard disk that was a freeze of 0.2 to 0.35 seconds each time. Porto keeps the save in memory and writes it on a thread of its own, in order, with the same care for a write that fails. In a 5-minute test on a hard disk there were 3 such freezes without it and none with it. SSDs did not have the problem, and nothing changes there.

### Small cards

On cards under 10 GB the game ran out of its texture memory: roads, faces and lights went missing, and on one RTX 3050 6 GB it closed seconds after the world loaded. larp fixed this after 1.3.1, and Porto brings the fix early, for these cards only. It can cost some frame rate: on another RTX 3050 the median went from 22 to 19 FPS. This line leaves when Porto moves to a larp version with the fix.

### Autosaves on small cards

*From 0.1.2.* The game keeps one sum of its streamed memory, as on the console, where the card's memory and the PC's are one. On a PC about a third of it is in the PC's memory only, yet the lower limit for small cards counted it as the card's. With little room left, an autosave could wait and then be skipped without a word.

Porto now counts the two apart, each against a limit of its own: the card's is 1,600 MB, in place of one limit of 2,400 MB of which about 1,590 MB were on the card. On a laptop RTX 3060 6 GB, there were 3 autosaves in 4 minutes with it and none without. On that laptop, whether it costs frame rate is not proven yet. If an autosave is ever skipped, the log now says so.

A limit you set by hand, and cards of 10 GB and more, stay as they were.

### Room for a load on small cards

*From 0.1.2.* In a loading pause the game needs a set of things in memory at once. On a small card the lowered limit could not hold them, and the game closed itself, after hours of play or in some missions. Porto now raises the limit for that wait, never past the game's own, and brings it back down 5 seconds after.

On a laptop RTX 3060 6 GB with the limit made small on purpose, the world loaded in none of 2 starts without it and in 4 of 5 with it. It has not been shown in normal play. While the limit is up, a 6 GB card can go past its memory, with slow frames for some seconds.

### Fewer freezes on new effects

*From 0.1.2.* The first time something new is drawn, such as an effect, the card has to get it ready, and larp waits for that: a freeze. Porto draws the frame without it and shows it once it is ready, so something may appear a moment late. Some things still wait, because leaving them out would look wrong, so some freezes remain, on hair and some lights for example.

With the preparation made 300 ms slower on purpose, 99% of frames took less than 99 ms on a street, against 360 ms without it, and less than 65 ms on a balcony, against 319. That is not normal play, and a real first session has not been measured. In one warm run each, the frame rate was the same: 25.5 FPS off, 25.9 on.

If you notice things appearing late, turn off **Fewer freezes on new effects** on the Porto page of F10. It takes effect at the next start.

### Intel processors

*From 0.1.2.* The game uses some processor instructions that Intel processors do not have. larp 1.3.1 stands in for each of them every time it runs. Porto replaces each place once, the first time, so the game then runs it without help.

The first part, for the waiting instructions, is larp's own change ([larpcity/larp#4581](https://github.com/larpcity/larp/pull/4581)), made after 1.3.1 and brought early; it leaves this page when Porto moves to a larp version with it. The second part, for one more instruction, comes from a larp pull request still open ([larpcity/larp#2289](https://github.com/larpcity/larp/pull/2289)).

On an i7-11800H, the times the game stopped for a missing instruction went from 22,000 to 29,000 a second to 900 to 2,100. How much faster the game gets is not proven: between nothing and 7% there. Processors that have the instructions, such as every Ryzen, are not changed.

*From 0.1.3,* the second part changes only the game's own code. Before, it could also change a place outside it. A place it has to leave alone is remembered, so Porto does not look at it again each time. This is by [LightzzN0C0DE](https://github.com/LightzzN0C0DE).

### A game file that cannot be opened

*From 0.1.2.* When Windows does not let a game file be opened, for example while an antivirus checks it, larp skips it without a word, and the game can crash later. Porto tries again for about 3 seconds, then stops at the start and says which file and Windows' own error. A file that is not there gets a warning with its path.

### When the card stops

*From 0.1.2.* When the card stops, or the game freezes for a long time, the log now says how far each of the card's queues had got and what the stopped one was working on. With `LARP_D3D12_DRED=1` it also says which of the game's memory a faulting address belongs to. It fixes nothing by itself: it is there for the AMD cards that still stop, so that the next log tells us more. Please send those logs.

### A record of failures

*From 0.1.3.* Porto keeps the last seconds of what it sent to the card in memory, 3 MB of it. When the card stops, the game freezes or it crashes, Porto writes that to a small file beside the log. At a later start the launcher adds what Windows recorded around that time, such as a driver that was reset.

The file has numbers, the names of your card and its driver, and Porto's version: nothing personal, and nothing of the game's. Nothing leaves your PC by itself. The file goes in the ZIP that **Save logs** makes, and you choose to send it. It fixes nothing: it lets us see the cause the first time, without asking you to make it happen again. A PC that turns itself off leaves no such file, only what Windows recorded.

### Ray-tracing memory is held longer

*From 0.1.3.* larp counts on the game to give ray-tracing memory back only once the card is done with it. We counted, and the game breaks that rule: 569 to 597 times a run on an RX 9060 XT, all as the world appears. Porto now keeps that memory until the card has finished.

We have not shown that this is why some AMD cards stop, so that may still happen. On the RX 9060 XT at 4K, the frame rate did not change beyond noise: 31.6 and 31.4 FPS with it, 30.5 and 31.6 without.

### Freed buffers

*From 0.1.3.* When the game freed a buffer, larp could clear its entry in the card's list while the card was still using it. larp fixed this after 1.3.1 ([larpcity/larp#6652](https://github.com/larpcity/larp/pull/6652), by aptenstudio), and Porto brings the fix early. As above, we have not shown that it is why some cards stop. This line leaves when Porto moves to a larp version with the fix.

## Controllers and display

### Controllers side by side

*From 0.1.3.* larp reads Xbox and PlayStation controllers by itself, and others through a library called SDL. Once SDL is there, larp uses it alone, and a DualSense loses its adaptive triggers, light bar and touchpad. Porto comes with SDL and uses all three ways at once:

- Xbox controllers, and any in Xbox mode, as before;
- DualSense, DualSense Edge and DualShock 4, with all they have;
- the others, such as Switch Pro, 8BitDo in its other modes and generic ones, through SDL.

Each controller reaches the game once. If a program such as DS4Windows, BetterJoy or Steam Input imitates an Xbox controller, only that one is used while it is connected. Porto also changes how a DualSense rumbles, so that its finer vibration can work and newer ones do not always rumble at full strength.

**We have not yet tried this on physical PlayStation, Switch or generic controllers.** Please tell us how yours does.

### V-Sync

*From 0.1.3.* An option in the launcher and on the Porto page of F10, off by default. It stops the picture from tearing. From your display's refresh rate and the FPS limit, Porto works out how many refreshes each picture stays: with a limit of 30, that is 2 on a 60 Hz display and 4 on a 120 Hz one. larp's "Sync interval" setting does not do this: it only changes the frame rate, and only without a limit.

The pace is even while your PC reaches the limit and the limit divides the refresh. F10 tells you when it does not, and which limits do. On a 60 Hz laptop, in the game's menu with a limit of 30, every picture stayed exactly 2 refreshes. A street held at 30 has not been measured.

Controls answer a little later: in that menu a picture took about 7 ms to reach the screen, against 1.5 to 3 ms without it. It does not work with NVIDIA Streamline's frame generation. It is built on work by [GabrielAndrade419](https://github.com/GabrielAndrade419).

## Frame generation

The generators are larp's. Porto changes when their frames are shown.

### Timing of generated frames

larp shows the first generated frame at once and spaces the others after it. Porto gives the first one its own moment too, and takes the pace from the last nine frames, hitches left out.

In our test with FSR 2x on an RX 9060 XT and a 120 Hz screen, the frame rate and the spacing on the screen did not change clearly. It has not been measured on NVIDIA or with a variable refresh rate.

### The FPS limit counts generated frames

With a limit of 60 and 2x, Porto shows at most 60 frames, 30 of them the game's own. In larp the limit only sets how often the game makes its own frames. Porto's way leaves time to show every generated frame. The cost is that a PC that could make more than 30 of its own won't, unless you raise the limit.

### Fast turns and fast driving

At a low frame rate, generated frames can smear when the camera turns fast, or double the edges of the car at speed. Two options in F10 skip the generated frame in those moments. The driving one leaves no generated frames above about 50 km/h, if the game runs at 30. Both were tested with FSR on an RX 9070 XT.

## Privacy and safety

### Tighter isolation

larp already keeps the game away from the internet, and we found nothing in larp that sends data. Porto closes what was left: HTTP requests fail even inside your PC, and the game gets a made-up name instead of your PC's. The code of a developer tool that could open a connection is gone; it was already off in larp's releases.

### Mods are off

larp loads the mods in its `mods` folder by itself. Porto does so only if you start `porto.exe` by hand with `LARP_MODS=1`. The launcher has no option for them.

## Menus

### The Porto page in F10

Porto's own options have a page of their own in the F10 menu. They take effect at the next start.

### The performance panel's size

In larp, the panel size setting changes only the small F9 panel. In Porto it also changes the larger one. At 100% both are the same.

## Native rendering, experimental

The game's graphics commands go through larp's translation. With **Native render** on, Porto sends part of them to the card with its own code. Each part went in only after the calls we sampled gave the same result as larp's, byte for byte.

**It is not faster today.** On an RX 9060 XT, in single runs, it handled 30 to 41% of the drawing commands. The frame rate went from no clear change with Series X quality to about 6% lower with Series S quality. Turn it on only if you are curious.

## What is the same

Almost everything else is larp's work: running the game, the shaders, ray tracing, the upscalers and frame generators, sound, controls, saves and most of the F10 menu.

Some things larp has and Porto does not:

- separate builds for NVIDIA, Intel Arc and Linux. Porto has one Windows build, based on larp's AMD one, for every card;
- the automatic search for MFG Unlocker and OptiScaler.

Porto's version number is its own:

| Porto | Stands on |
|---|---|
| 0.1.0 beta | larp 1.3.0 |
| 0.1.1 beta | larp 1.3.1 |
| 0.1.2 beta | larp 1.3.1 |
| 0.1.3 beta | larp 1.3.1 |

## How this file is kept

Each new version adds its differences here. When larp takes one of them, or does it better, its line leaves.
