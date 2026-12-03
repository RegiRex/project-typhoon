# Project Typhoon

Native ports of Wii games through static recompilation: the game's own
PowerPC code translated ahead of time to C++, compiled for ARM (Android) and
x86-64 (Linux), running on a replacement for the Wii's hardware. The name
is a nod to Operation Rainfall.

Games, in order:

1. **The Last Story** (North American release) — the proving ground
2. **Pandora's Tower**
3. **Xenoblade Chronicles**

Targets: Android first (AYN Thor as the reference device, stock drivers;
also Retroid Pocket Duo and Anbernic RG DDS), and Linux (Arch and Fedora).

This is the **steady track**: the work is split so that the person driving
it learns how a recompilation port is built, step by step. A separate fast
track, [typhoon-fast](https://github.com/RegiRex/typhoon-fast), aims to boot
The Last Story as quickly as possible; what it learns flows back here.

## What we build on

We do not start from zero. Project Typhoon builds on existing open work,
checked on 2026-12-02 (details in [docs/upstream.md](docs/upstream.md)):

- [wiikit](https://github.com/vs-sr-dev/wiikit) (MIT): a game-agnostic Wii
  toolkit with a disc reader, a PowerPC decoder, a static recompiler to C++
  and a runtime that stands in for the Wii's hardware.
- [pc-thelaststory](https://github.com/vs-sr-dev/pc-thelaststory) (MIT): a
  PC port of The Last Story on wiikit that already plays into Chapter 1 at
  30 fps. It targets the European disc (SLSP01) on Windows with OpenGL.
- [TheLastStoryDecomp](https://github.com/TheSoraHD/TheLastStoryDecomp)
  (CC0): a matching decompilation of the European executable, about 86% of
  functions matched.

What Project Typhoon adds: the **North American** disc, **Linux** and
**Android** builds, a renderer that runs well on the Thor's GPU, and then
the next two games.

## Bring your own disc

This repository holds code and documentation only. **No game files, ever**:
no disc images, executables, extracted assets, saves or NAND dumps. You need
your own copy of each game. Everything derived from a disc lives in
`build/`, which git ignores.

## Layout

    docs/PLAN.md        milestones, who does what, and the 2027 target
    docs/upstream.md    the projects we build on, verified
    docs/primer/        the Wii and PowerPC primer (to be imported)
    docs/learning/      a log of what was learned, session by session
    docs/notes/         technical notes on the games and the port
    tools/              Project Typhoon's own scripts
    build/              (not in git) your disc and everything derived from it

Upstream code (wiikit, the port) will come in as git submodules in
Milestone 1, so we can follow upstream and send fixes back.

## Status

Milestone 0 (repository set up). See [docs/PLAN.md](docs/PLAN.md).

## Licence

GPL-3.0-or-later (see [LICENSE](LICENSE)). Copyleft: anyone who shares a
modified version must share its source under the same terms.

The projects we build on keep their own licences: wiikit and
pc-thelaststory are MIT, the decompilation is CC0. Both may be used in a
GPL project. Fixes we send upstream to wiikit go under wiikit's MIT
licence, so every port can use them.

Nothing here covers the games themselves, which remain the property of
their rights holders.
