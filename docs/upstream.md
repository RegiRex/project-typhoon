# Upstream projects

Checked on 2026-12-02 from each project's README (Pandora's Tower and
Xenoblade rows updated 2026-12-03). Recheck before relying on
any number here; these projects move quickly.

| Project | Licence | What it is | State |
|---|---|---|---|
| [vs-sr-dev/wiikit](https://github.com/vs-sr-dev/wiikit) | MIT | Game-agnostic Wii and GameCube toolkit: disc images (.iso, .wbfs, .rvz, .wia), executables, a Gekko (PowerPC) decoder, a static recompiler to C++, and a runtime replacing the hardware | Used by about ten ports, The Last Story among them |
| [vs-sr-dev/pc-thelaststory](https://github.com/vs-sr-dev/pc-thelaststory) | MIT | The Last Story's port on wiikit: hooks, names, the game's own layer, a shader list | Plays from boot into Chapter 1 and the first save, 16:9, steady 30 fps, Classic Controller. Fog not drawn yet; 60 fps is next |
| [vs-sr-dev/wii-thelaststory-re](https://github.com/vs-sr-dev/wii-thelaststory-re) | not stated | Reverse engineering notes on the game's LastWorld engine and its formats | Reference |
| [TheSoraHD/TheLastStoryDecomp](https://github.com/TheSoraHD/TheLastStoryDecomp) | CC0 (libraries keep their own) | Matching decompilation with decomp-toolkit: C/C++ that rebuilds a byte-identical `main.dol` | 15,631 of 18,109 functions matched (about 86%) as of 2026-11-15 |
| [RecompPort/pandora-tower-pc](https://github.com/RecompPort/pandora-tower-pc) | MIT (per README) | Pandora's Tower port on wiikit, Windows and Linux, NA/EU/JP discs | Version 1.2, playable. See `docs/next-games.md` |
| [xbret/xenoblade](https://github.com/xbret/xenoblade) | CC0 | Xenoblade Chronicles decompilation (JP/EU/US). No AI-assisted contributions accepted | In progress; see `docs/next-games.md` |
| [Aelbannan/xenoblade](https://github.com/Aelbannan/xenoblade) | CC0 | AI-driven fork of the above, US by default | 44.3% of code by size (2026-12-03) |

## What matters for us

- **Region.** The port and the decompilation both use the European disc,
  `SLSP01`. Their addresses are that executable's. Our disc is North
  American, so mapping addresses is early work (Milestone 2).
- **Platform.** The port builds with MSYS2 clang on Windows and draws with
  OpenGL 4.5. Linux should be close; Android needs a different graphics
  path.
- **How the pieces fit.** wiikit does the translating and stands in for the
  hardware. The port holds what is particular to The Last Story. The
  decompilation gives names and readable source for the game's functions,
  which makes the recompiled code far easier to understand and debug.
- **Assets.** All three are bring-your-own-disc, as are we.
