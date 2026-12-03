# The next two games: Pandora's Tower and Xenoblade Chronicles

A survey of existing work, checked on 2026-12-03 from each project's README
and public pages. These projects move quickly; recheck numbers before relying
on them. Where something could not be confirmed, it says so.

## The short version

- **Pandora's Tower is nearly done for us.** A finished wiikit port exists,
  already runs on Linux, and accepts the North American, European and
  Japanese discs. It is built on the same toolkit as The Last Story, so the
  Android work we do for The Last Story should carry over to it almost whole.
  It is the natural second game.
- **Xenoblade Chronicles (Wii) has no port yet**, only decompilations: about
  44% of the game's code is rebuilt as matching C++ in the most advanced
  one. Bringing it into Typhoon means writing a new wiikit port for it, which
  is the biggest job of the three games.
- **Other Xenoblade versions:** the Switch games have the most activity (a
  private Definitive Edition recompilation that reaches Colony 9, a playable
  Xenoblade 3 recompilation, an early Xenoblade X one, a Xenoblade 2
  decompilation). Nothing was found for the 3DS version.

---

## Pandora's Tower (Wii)

### RecompPort's PC port

| | |
|---|---|
| Where | [RecompPort/pandora-tower-pc](https://github.com/RecompPort/pandora-tower-pc). Its README links to `pandoras-tower-pc` (with an s), which could not be reached from here; the spelling without the s is the one that served the README and the one the news article links |
| What | A native port made with wiikit's recompiler, plus a launcher, installer, game layer and fixes to wiikit's runtime |
| Licence | MIT, per its README (the licence file itself could not be fetched from here) |
| Discs | North America `SX3EXJ`, Europe `SX3P01`, Japan `SX3J01`. Its setup checks that `main.dol` is exactly one of the versions it has analysed |
| Platforms | Windows 10/11 and Linux x86-64 (Arch, Fedora, Ubuntu and others), OpenGL 4.5. Steam Deck script, untested on a Deck. No macOS, no Android, no ARM |
| How far it plays | Version 1.2 calls itself playable in all three regions. Up to 5x resolution, 60/90/120 fps by interpolation (the game still runs at 30 inside), texture packs, gamepad, mouse and keyboard, gyro and real Wii Remote, cheats |
| Activity | Covered in the news on [2026-10-23](https://www.generationamiga.com/2026/10/23/pandoras-tower-comes-to-pc-with-120fps-support-and-improved-graphics/) at release; now at 1.2, so it has had at least two releases since. Commit dates and stars could not be read from here |

Known limits from its README: the disc image must be an ISO (convert a
`.wbfs` with Dolphin: right click, Convert File, ISO); a real Wii Remote aims
only with MotionPlus; some Wii Remote button icons are missing on keyboard.

No decompilation of Pandora's Tower was found. The port carries its own map
of the game instead: `tools/names-manual.tsv` (functions it identified, with
the evidence) and `tools/names-cache/` (names for every function in each
region).

### What it would take to bring it into Typhoon

**Linux.** Already there. On Omarchy it should be:

    ./install-linux.sh "/path/to/Pandora's Tower.iso"

The fast track would wrap that in a build script like The Last Story's, to
keep the upstream pinned and the disc outside the repository.

**Android.** The same wall as The Last Story, and the same tools climb it:
the generated C++ has to build for ARM64, and the OpenGL 4.5 renderer needs
a GLES or Vulkan path. Both games use wiikit's runtime, so whatever we build
for The Last Story on the Thor is shared, and Pandora's Tower adds only its
own layer (`tools/pandora.cpp`) and its patches on top. One thing to watch:
the port patches wiikit itself (`tools/patches/`), so its wiikit is not
quite the same as The Last Story's. Merging the two sets of runtime fixes is
the main piece of Typhoon-specific work.

**What I need from your disc.** Which region it is (the ID is on the disc
label or shown by Dolphin). If it is one of the three above, the port
already checks the executable for us; nothing more to compare.

---

## Xenoblade Chronicles (Wii)

No native port of the Wii version was found, on wiikit or elsewhere. What
exists are decompilations: projects that rewrite the game's code as C++
which compiles back to the exact same machine code. A decompilation does not
play by itself (it rebuilds the Wii executable), but it is the best possible
map for a port: real names and readable code for every function it covers.

### xbret/xenoblade (the main decompilation)

| | |
|---|---|
| Where | [xbret/xenoblade](https://github.com/xbret/xenoblade) |
| Licence | CC0 (public domain) |
| Discs | Rebuilds the Japanese, European and US executables; Japanese is the main one. It needs `sys/main.dol` and `files/rels/*.rel` from your disc |
| Platforms | Builds on Windows, macOS, Linux (it produces a Wii executable either way) |
| How complete | Not readable from here: its progress page (decomp.dev) blocks automated reading. Its README shows live badges |
| Activity | 285 commits, 134 stars, 13 forks, a Discord |
| Note | Its contribution rules say **no AI-assisted contributions**. We can use it (CC0 allows anything), but anything I write must not be sent back to it |

### Aelbannan/xenoblade (an AI-driven fork)

| | |
|---|---|
| Where | [Aelbannan/xenoblade](https://github.com/Aelbannan/xenoblade) |
| Licence | CC0 |
| Discs | Same three; works on the US executable by default |
| How complete | 15,403 of 19,300 functions accepted, but only 44.3% of the code by size: the small functions are done and the big ones remain |

### What it would take to bring it into Typhoon

A new wiikit port, from scratch, the way RecompPort did Pandora's Tower:

1. Run wiikit's recompiler on `main.dol`. Xenoblade also loads code from
   `.rel` files (Wii modules loaded at run time); whether wiikit already
   handles those is unconfirmed and is the first thing to check.
2. Name functions from the decompilation's symbol list, so the recompiled
   code is readable and SDK calls can be hooked.
3. Write the game layer: controls, start-up screens, frame pacing.
4. Fix what the runtime gets wrong for this game. Xenoblade streams a large
   open world, so expect more graphics and disc-reading work than the other
   two.

Then Linux and Android follow the same path as the other two games. This is
months of work, not days, but much of it is the same kind of work as making
the shared tool, which is the point of Typhoon.

**What I need from your disc.** The region, and the SHA-1 of `main.dol` once
extracted (the same check `tools/dol_id.py` does for The Last Story in the
fast track). The known hashes:

| Region | `main.dol` SHA-1 |
|---|---|
| Japan | `a564033aee46988743d8f5e6fdc50a8c65791160` |
| Europe | `10d34dbf901e5d6547718176303a6073ee80dda2` |
| US | `214b15173fa3bad23a067476d58d3933ad7037b7` |

Unlike The Last Story, all three regions are covered by the decompilation,
so any of them is fine.

---

## Other versions of Xenoblade (for interest, not Wii)

These are Switch games (ARM64), so wiikit does not apply. They need your own
Switch dumps and console keys, never shared.

| Project | Game | Licence | State |
|---|---|---|---|
| [Glitxhhh/XenobladeChroniclesRecompiled](https://github.com/Glitxhhh/XenobladeChroniclesRecompiled) | Xenoblade Chronicles: Definitive Edition | GPL-3.0-or-later | Source is private for now. Reaches Colony 9 from a save at 20 to 25 fps on Windows with Vulkan. No release; Linux planned later. One developer, AI-assisted |
| [jmars125/xc3-recomp](https://github.com/jmars125/xc3-recomp) | Xenoblade Chronicles 3 | MIT | Playable on Windows from New Game through story and battles. Linux builds but is untested |
| [jmars125/xcx-recomp](https://github.com/jmars125/xcx-recomp) | Xenoblade Chronicles X: Definitive Edition | not checked | Early. New Game, cutscenes and play on Windows at 60 fps; v0.1.22 on 2026-11-28 |
| [KevinBonnoron/xc2-decomp](https://github.com/KevinBonnoron/xc2-decomp) | Xenoblade Chronicles 2 | not checked | Matching decompilation, 68.6% of code by size |
| [ScanMountGoat/xc3_lib](https://github.com/ScanMountGoat/xc3_lib) | Switch games' file formats | not checked | Model and texture tools |

### A note for later: the Wii U

wiikit could one day grow to cover the Wii U. The processor side is the easy
half: the Wii U's CPU is essentially three of the Wii's PowerPC cores, with
the same instructions, so the translating part carries over, plus work to
run three cores at once. Everything around it is different. Wii U programs
are a different file format (`.rpx`, with libraries loaded at run time), the
games call a real operating system's libraries instead of carrying their own
copy of an SDK, and the graphics chip is an AMD design with its own command
set and shaders, nothing like the Wii's. That means a new loader, stand-ins
for the system libraries, and a new graphics backend, for which the Cemu
emulator's source is the reference. It is a sibling of wiikit more than an
extension of it: possible, but a project of its own.

### Xenoblade Chronicles 3D (3DS)

No decompilation, port or modding toolkit was found. The
[Cutting Room Floor](https://www.tcrf.net/Xenoblade_Chronicles_3D) notes
leftover debug text and source paths in its executable, an unused fourth
map piece (`ma0602`), and a few file-layout oddities.

What is unique to it, and could inspire dual-screen mods for the Android
port (Thor, Duo and RG DDS all have two screens):

- **Bottom screen**: the party's health and status, and a small mini-map,
  moved off the main view so the top screen is mostly the world.
- **Collection mode**: a model viewer and a jukebox, unlocked with tokens
  from StreetPass, Play Coins or the Shulk amiibo. Music keeps playing with
  the system closed. The Switch Definitive Edition dropped both, and amiibo.
- **Controls**: the New 3DS C-stick and ZL/ZR, otherwise the Wii Classic
  Controller layout.
- Smaller changes: English voices only, a fixed subtitle typo.

**Plan: recreate them as optional mods, not decompile them.** The 3DS
version is a different program for a different processor (ARM), with no
decompilation to start from, so decompiling it would be a second project as
big as the first. Its features are simple to describe and can be rebuilt on
top of the Wii version instead:

1. A second-screen panel: party health, status and a mini-map, read from the
   game's memory and drawn on the bottom screen. The Wii decompilation tells
   us where those values live. The top screen can then hide the same HUD.
2. A jukebox and model viewer, built from the music and models on the
   player's own Wii disc. No 3DS files needed.
3. Everything off by default, so the port still plays exactly like the Wii.

The second-screen panel needs Typhoon's Android runtime to support two
displays first, which the Last Story port will need anyway on the Duo and
RG DDS.

## What could not be checked from here

- The Pandora's Tower port's commit history, licence file and stars.
- The main Xenoblade decompilation's percentage.

Both are one look at the GitHub page in a browser.
