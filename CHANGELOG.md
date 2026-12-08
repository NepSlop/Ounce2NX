# Changes

What each release fixes, adds, improves or removes. The release workflow puts
a version's list into its release notes (`scripts/release-notes.sh`).

## Unreleased

### Improved

- Shader packs: compiled shaders are kept in a cache in the work folder
  (`uam-cache`) and shared by every game, game version and build. Building
  the pack for a new game version, in a new work folder or after a fresh
  extraction compiles only the shaders no build compiled before. Shaders
  already compiled in existing work folders go into the cache at their next
  build.
- Shader packs build faster:
  - The shader compiler (uam) uses a faster memory allocator (mimalloc):
    about 15% less time per shader, with the same result.
  - The translator compiles its own code once, fully optimised, instead of
    in two tiers: about 15% less time per shader, with the same result.
  - Builds use every CPU thread by default (it was every thread but two),
    at a low priority, so the rest of the PC stays responsive. On an
    8-thread PC that is a third more work at once.
  - The translator keeps every thread busy until the last shaders, the
    largest first, and the log says how long translating took
    (`xlate_times.tsv` in the build folder lists each part).
- Setup and the shader pack log warn when the work folder or the dump is on
  a slow drive, such as a Windows drive in WSL2 (`/mnt/c`). A build makes
  and deletes files for every shader, which takes many times longer there.
- Movie packs: the ffmpeg installed on your PC is found even when it is not
  on the app's `PATH` (for example `/usr/local/bin`, `/snap/bin`, Homebrew
  or `~/.local/bin` with an AppImage started from the menu), and an ffmpeg
  without VP9 is passed over for an installed one that has it.

## 0.1.3

Build your titles again for this version.

### New

- FXAA for games that use DLSS. The Switch 1 can't run DLSS, so the
  runtime replaces it with a plain upscale, and these games had no
  anti-aliasing. A game's profile can now turn on the runtime's FXAA
  there, as an Anti-aliasing setting.
- Fast Fusion: new setting **Anti-aliasing**, with Forced FXAA (the
  default) or Off.
- New render resolutions 704x396, 576x324 and 448x252, also for Lowest
  resolution.
- Settings app: **Reset to defaults** on each game's page.
- Remove a game's files from the SD card, or uninstall it, from the
  settings app or the desktop app.
- Each game keeps its own logs.

### Fixed

- Mario Tennis: **Forced FXAA** now stays on when the resolution drops.
  **Off** turns FXAA off everywhere.
- Continuing a stopped shader build no longer translates every shader
  again.

### Changed

- New defaults: Lowest resolution 704x396 in all three games, and
  Upscaling Bilinear + sharpening in Mario Tennis and Pokopia. They apply
  to a new install or after **Reset to defaults**.
- The desktop app asks you to build a title again only when the
  runtime's code changed, not after every update.
- The desktop app says when a shader pack you picked yourself needs
  building again.

## 0.1.2

### Fixed

- Some shaders drew wrong in every game. In Fast Fusion the desert track
  covered the race track.

### New

- Building a shader pack again after an update builds only the shaders
  that changed.
- New setting **Rebuilds**: write the whole pack again, or only a small fix
  pack.

### Removed

- Fast Fusion: the Parallax depth setting.

## 0.1.1

### Fixed

- Fast Fusion: a crash after a race.

## 0.1.0

- First release.
