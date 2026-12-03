# Plan

**Target:** The Last Story (North American disc) playable on the AYN Thor,
stock drivers, by the end of 2027. Ambitious, not promised.

**How the work is split.** Each milestone lists what Tanner does, what
Claude does, and a checkpoint: what you should be able to explain when the
milestone is done. Tanner runs the commands on real hardware (Omarchy, the
Thor) and makes the calls; Claude explains, writes the larger pieces of
code, and reviews. Every change lands through a pull request, so there is
always a readable record of what changed and why.

**The fast track** ([typhoon-fast](https://github.com/RegiRex/typhoon-fast))
races ahead on booting the game. When it solves something, we bring the fix
here through a pull request that explains it, instead of copying it blind.
That turns its results into lessons.

---

## Milestone 0 — Repository (this pull request)

- Claude: layout, this plan, the upstream survey, the `.gitignore` that
  keeps game files out.
- Tanner: review and merge. Choose a licence (MIT suggested). Bring the
  primer from the earlier project into `docs/primer/`.
- Checkpoint: you know what wiikit, pc-thelaststory and the decompilation
  each do, and why we build on them.

## Milestone 1 — Toolchain on Linux (December 2026 to January 2027)

- Tanner: install Python 3, CMake, Ninja, clang, SDL3 and Dolphin on
  Omarchy. Add wiikit and pc-thelaststory as submodules. Run
  `python -m wiikit.disc <your .wbfs> --info` on your North American disc
  and record what it says (the game ID, the partitions) in
  `docs/notes/disc-na.md`.
- Claude: explain each tool as it goes in, and fix the Windows-only
  assumptions in the upstream build (it uses MSYS2 clang) for Linux.
- Checkpoint: you can explain what a Wii disc contains (partitions,
  encryption, the file system, `main.dol`) and what each tool did to it.

## Milestone 2 — Reading the executable (January to March 2027)

The upstream port and the decompilation both target the European
executable. Every address they use is that executable's. The North
American one is built from nearly the same source, so most functions exist
in both, at shifted addresses.

- Tanner: work through the primer's PowerPC chapters with real code: open
  `main.dol` in Ghidra and in `wiikit.ppc`, find five named functions from
  the decompilation in your North American executable.
- Claude: write a tool that maps European addresses to North American ones
  (matching functions by their bytes, as the port's `sigmatch.py` does with
  Dolphin's signature database), and port the hooks in the port's
  `tls-hooks.txt` over.
- Checkpoint: you can read a short PowerPC function and say what it does,
  and you understand why a recompiler needs names and function boundaries.

## Milestone 3 — Booting the North American disc on Linux (March to May 2027)

- Tanner: run the recompiler on your executable, build, boot. Keep the
  session log in `docs/learning/`. Report what breaks.
- Claude: diagnose the breakage with you, explain each fix, and send fixes
  that every Wii game would need upstream to wiikit.
- Checkpoint: you can trace a crash from the log to the recompiled C++
  function and back to the PowerPC it came from.

## Milestone 4 — Android build (May to August 2027)

The recompiled C++ is compiled straight to ARM64 with the Android NDK.
Nothing is interpreted at run time; the app is a thin launcher around it.

- Tanner: set up the NDK and an Android project, sideload builds to the
  Thor, report how they run.
- Claude: make the runtime build for Android (SDL3 has an Android
  backend), move the renderer from desktop OpenGL 4.5 to something the
  Thor's driver runs well, and add file picking for your own disc.
- Checkpoint: you understand the path from PowerPC to C++ to ARM64, and
  why graphics is the only part still translated while the game runs.

## Milestone 5 — Renderer and performance on the Thor (August to November 2027)

- Decide between OpenGL ES and Vulkan for the Thor, measured, not guessed.
  Vulkan is the likely answer for frame pacing on stock drivers.
- Shader compile stalls (the port already keeps a shader list for this),
  steady 30 fps first, then the 60 fps work the upstream port has started.
- Controls mapped to the handheld's buttons with no added latency.

## Milestone 6 — Playable (by December 2027)

- A full playthrough on the Thor: saves, cutscenes, audio, every chapter.
- A short list of known issues, and a release build anyone with their own
  disc can install.

---

## After The Last Story

- **Pandora's Tower.** A wiikit port already exists
  ([RecompPort/pandora-tower-pc](https://github.com/RecompPort/pandora-tower-pc),
  Windows). Check its licence and region before deciding to build on it.
- **Xenoblade Chronicles.** A decompilation exists
  ([xbret/xenoblade](https://github.com/xbret/xenoblade), CC0); The Last
  Story's decompilation already borrows its Nintendo SDK code.

Each new game should need less work than the last, because what every Wii
game needs goes into the shared toolkit, and only the game's own quirks
stay in its port.

## Open questions

- The North American game ID and how far its executable differs from the
  European one (Milestone 1 answers this).
- The licence for this repository.
- Whether to keep using upstream wiikit as a submodule or fork it once the
  Android work starts.
