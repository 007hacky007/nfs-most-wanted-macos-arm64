# NFSMW for Apple Silicon

Play **Need for Speed Most Wanted (2005)** natively on your Apple Silicon Mac,
built from your own Windows game copy. NFSMW turns your PC copy of the game
into a Mac app with native ARM64 code, Metal graphics and CoreAudio sound.

<p align="center"><img src="docs/images/launcher.png" width="420" alt="NFSMW launcher with resolution and game mode"></p>

## What you get

- The original game: menus, profiles, Quick Race and the Career, compiled to
  native ARM64 code.
- A launcher before each game with the resolution (4:3, 16:9, 16:10 and other
  supported sizes) and three game modes:
  - **Standard**: the game as released, updated to v1.3.
  - **HQ visuals only**: standard gameplay, car list, shaders, audio and
    videos, with the Most Wanted HQ world and existing-car visual files.
  - **Full HQ**: the Most Wanted HQ 1.20.9 mod with its added cars, modern
    shaders, Xbox 360 lighting and HQ audio.
- WidescreenFix for native resolution, aspect, HUD and movie handling.
- The original music, sound, videos and in-engine cutscenes.
- Keyboard and game-controller input through native macOS interfaces.
- Your own saves, kept apart from the game files. Your game copy is never
  changed.

## What you need

- A Mac with Apple Silicon (M1 or later) and **macOS 12 or newer** for NFSMW
  Builder. On macOS 11, use [Build from Terminal](#build-from-terminal)
  instead.
- Your own copy of **Need for Speed Most Wanted (2005) for PC, USA English
  Black Edition (4 CDs)**: an installed game folder, or the four disc images.
  See [Which game copy works](#which-game-copy-works).
- About **45 GB of free space** while the build runs. The finished app is
  about **16 GB**; the build files are removed automatically afterwards.
- An internet connection. The first build downloads **3.36 GB** once, mostly
  the Most Wanted HQ package; later builds reuse it.

NFSMW Builder installs everything else for you: its own Python and build
tools. Only the Xcode command line tools come from Apple, and the Builder asks
macOS to install them.

## Build your game

NFSMW Builder is a small app that checks what is missing, fixes it with one
button per item, and builds NFSMW.app from your own game copy. You never open
Terminal.

<p align="center">
  <img src="docs/images/builder.png" width="460" alt="NFSMW Builder checklist with every row green, the game copy recognised as the USA English Black Edition on 4 CDs and the Build NFSMW.app button enabled">
</p>

1. Download `NFSMW-Builder.dmg` from the
   [Releases page](../../releases/latest) of this repository and open it. You
   do not need to copy NFSMW Builder anywhere.
2. Run **NFSMW Builder** from the opened disk.

NFSMW Builder is not signed by Apple, so macOS asks once before it opens. The
same steps are drawn on the disk's background.

**On macOS 14 or older:** right-click **NFSMW Builder** and choose **Open**.

**On macOS 15 or newer:**

1. macOS says it cannot be opened. Click **Done**.
2. Open **System Settings**, then **Privacy & Security**, and scroll down.
3. Click **Open Anyway** next to "NFSMW Builder" was blocked, then confirm.

### The checklist

The Builder shows a checklist. Green rows are ready, orange rows are handled
automatically during the build, and red rows need you.

- **Mac**: Apple Silicon and macOS 12 or newer.
- **Xcode command line tools**: **Install...** opens Apple's installer (about
  2 GB). The row turns green by itself when it is done.
- **Build tools**: **Install** downloads the Builder's own Python (about
  90 MB) and its packages. It never touches other Python installations or
  Homebrew.
- **Downloads**: the official 1.3 patch, WidescreenFix and Most Wanted HQ
  (3.36 GB together). They are downloaded during the build, or now with
  **Download now**. An interrupted download continues where it stopped. If
  you already have `MW_HQ_1.20.9.zip`, choose **Use a file I already have...**;
  it is checked and copied, and your file is not changed. If the download
  keeps failing, **Open the download page** opens it in your browser.
- **Game copy**: click **Choose...** or drag your game folder, a folder with
  the disc images, all four images at once, or an NFSMW.app built earlier
  onto the window. The check takes
  a few seconds to a minute. If your copy is rejected, the row says what is
  wrong; **Which copy works?** lists the accepted discs and files with their
  sizes and checksums, and **Copy details** copies the findings for a bug
  report.
- **Destination**: where NFSMW.app is placed. The default is Applications.
  An existing NFSMW.app built by NFSMW Builder is replaced; a different app
  with that name is never touched.
- **Free disk space**: about 45 GB while building, plus 18 GB on the
  destination disk when it is a different disk. If an earlier build was
  cancelled or failed, **Delete temporary files** shows and frees its space.
  It deletes only what that build left in the Builder's work folder,
  including an NFSMW.app it built but did not install; an installed
  NFSMW.app, your game copy, saves, settings, Python and the downloads stay.

Fix the red rows, then click **Build NFSMW.app**. The build takes about 25
minutes, longer on the first build while Most Wanted HQ downloads, and you can
keep using your Mac. **Cancel** stops it and removes its files.

When it finishes, NFSMW.app is in the destination folder. Click **Play** or
**Show in Finder**. The temporary files are deleted automatically and the
window says how much space that freed; NFSMW.app, your game copy, the
Builder's Python and the downloads are kept. **Delete downloads** deletes
the cached official patch, WidescreenFix and Most Wanted HQ (3.4 GB) too;
NFSMW.app keeps working, and the next build downloads them again.

If a step fails, the Builder names it in plain words. **Copy log** copies
everything for a bug report, and **Try again** returns to the checklist.

### Playing

Open NFSMW.app. Choose a resolution and game mode, then click Play.

The app is self-contained: your game files are inside it, so it needs no game
folder and keeps working after you move it anywhere. The app itself is never
written to while you play. If its game files are missing or damaged, it says
so and quits; build the app again with NFSMW Builder.

Click the title screen to continue. Use arrows and Enter in menus, arrows to
drive, and Esc to pause. The window close button and Cmd-Q request a normal
game shutdown.

Startup shows an animated loading bar, elapsed time and the number of shaders
ready. It stays visible until the first game frame appears. Graphics
preparation can still take tens of seconds, depending on mode and shader cache.

Saves live under `~/Library/Application Support/NFSMW/Saves`. HQ visuals and
Full HQ use separate `HQVisuals` and `HQFull` save folders. The latest app log
is `~/Library/Logs/NFSMW/last-run.log`.

### Updating

New features come with a new NFSMW Builder. With **Check for updates** on
(the default), the launcher asks GitHub once a day whether a newer Builder is
out and, if so, shows **What's new**, **Download** and **Not now**. Download
opens the disk image in your browser; the launcher never downloads or runs
anything itself. Turn the setting off and the launcher makes no network
request at all. An app built from Terminal has no Builder version, so it
checks nothing; build it again to update.

Open the new Builder and it finds your NFSMW.app (in the destination you used,
otherwise in Applications) and uses the game inside it, so you do not need
your discs again. The game row says so and the button reads
**Update NFSMW.app (old -> new)**. The app keeps your original game files
and the rest of your game copy next to everything the build made from them;
the Builder checks those original files exactly like a game folder, checks
the rest against the inventory the build recorded in `install-manifest.json`
and makes everything else again from them and the pinned downloads, so
nothing from the older version is carried over.
The old app is only read and stays in place until the new one is complete; on
the same disk the files are cloned, not copied. If the game inside it is
missing or modified, or the app comes from an earlier Builder that left the
extras of your copy out, the row asks for your original game copy instead.
Quit NFSMW before you click Update. Saves and settings are kept.

## Which game copy works

You need **Need for Speed Most Wanted (2005) for PC, USA English Black Edition
(4 CDs)**, either original or updated to v1.3. It can be:

- a folder with the installed game (`speed.exe`, `CARS`, `GLOBAL`, `MOVIES`,
  `SOUND` and `TRACKS`),
- a folder with the four disc images (ISO, or BIN/CUE), or
- the four disc images chosen together.

Other regions, the DVD edition, Most Wanted (2012), console versions, repacks
and modified copies do not work. You do not need to install any patches: the
build applies the official 1.3 update and everything else it needs.

The check looks at the files inside your copy, not at a checksum of a whole
disc image, so any image format that holds the right files works. If your copy
is rejected, the Builder's **Which copy works?** button lists what is
accepted. The exact sizes and checksums are in
[Checksums and byte sizes](#checksums-and-byte-sizes) below.

---

# Technical details

The rest of this page is for power users, LLM agents and anyone curious about
how the build works.

**This repository contains no EA game code or game assets.** You must supply
the game. Extracted files, downloaded patches and locally generated game code
remain in ignored build directories.

The port compiles the game into ARM64 and renders through Metal. Its macOS
launcher offers resolution and three game modes: Standard, HQ visuals only,
and Full HQ. The build targets **Most Wanted (2005) PC v1.3, USA English
Black Edition**. Use the verified original four-CD data described below; the
builder installs the official 1.3 update automatically.

## Build from Terminal

You need an Apple Silicon Mac with macOS 11 or newer, internet access and about
45 GB of free space for the build (the measured peak is 33 GB plus 3.4 GB of
downloads, plus some room to spare). Install the Xcode command-line tools and build dependencies
once. The second command uses Homebrew and supplies Python 3.12 or later:

```sh
xcode-select --install
brew install python cmake boost xz rust
```

Open Terminal in this repository and run one command:

```sh
./build.sh "./my-game-copy"
```

The source can be:

- A folder containing extracted game files, including `speed.exe`, `CARS`,
  `GLOBAL`, `MOVIES`, `SOUND` and `TRACKS`.
- A folder containing all four supported ISO disc images.
- A folder containing the supported BIN/CUE disc set.
- All four images supplied as separate arguments, for example
  `./build.sh "./disc 1.iso" "./disc 2.iso" "./disc 3.iso" "./disc 4.iso"`.

Image filenames and argument order do not matter. BIN/CUE support covers
single-track MODE1/2048 and MODE1/2352 data discs. Keep each CUE beside its BIN.
Audio tracks, multiple tracks and nonzero track offsets are not supported.

The script creates its Python environment, extracts and checks your game files,
downloads and verifies the patches, builds native extraction tools, generates
the game and mod code locally, and signs the app for local use. Windows
installers are read as data and are never executed. The initial download
includes the 3.34 GB HQ package; the launcher lets you choose whether to use
its visual assets or full mod behavior. Verified downloads are cached.

When the build finishes, open **`out/NFSMW.app`**. Your verified game copy
is bundled inside the app, so you can move it to Applications or anywhere
else; it never reads a game folder outside the app. Choose a resolution and
game mode, then click Play. Your source copy is preserved.
A failed build preserves the previous app; diagnostic logs remain under `out/`.

Packaging extracts the original Windows icon from your verified `speed.exe`
and converts it to the macOS app icon. The icon is generated locally from your
game copy; no original game icon is included in this repository.

## Supported game copy in detail

**Expected data edition:** the USA English Black Edition four-CD PC release
of Need for Speed Most Wanted (2005). **Prepared and tested game version:**
**v1.3**. This does not refer to Most Wanted (2012), a console release or an
arbitrary executable labeled 1.3.

An extracted copy can contain the verified original disc files or their
official 1.3 replacements. The builder always applies the pinned official
1.3 patch and prepares the supported runtime itself. You do not need to
install patches or find a replacement executable manually. Other regions,
DVD editions, repacks, incomplete copies and unknown modified files are not
accepted by the current checksum profile.

Compatibility is determined by the **extracted files and executable bytes**,
not filenames, version strings or a whole-ISO/BIN checksum. Every required
file is checked by size and SHA-256. The profile describes 1,406 required game
asset files plus `speed.exe`, with additional checks for recognized optional
files such as the supplied D3DX DLL. All accepted per-file alternatives are
recorded in `tools/game_checksums.json`. The Checksums and byte sizes section
below explains which files each checksum describes.

### What has been tested

| Input or runtime | Verification performed |
| --- | --- |
| USA English Black Edition, four ISO discs | Complete fresh extraction, per-file checks, official 1.3 patching, HQ preparation, native translation and signed app build |
| Same four-disc payload in BIN/CUE | Actual disc extraction and extracted-file checks passed; uses the same remaining build pipeline, without a separate complete BIN-to-app build |
| Extracted, officially patched 1.3 installation | Actual file staging and checksum checks passed; a separate complete folder-to-app build has not been run |
| Original disc executable and assets | Verified from the four-disc source and upgraded to 1.3 during the complete ISO build; the unpatched executable is not the runtime target |
| Prepared v1.3 Standard and HQ visuals | Menus, driving, pause/restart, sound/music, opening videos and following in-engine cutscene exercised in native runs |
| Prepared v1.3 Full HQ, HQ package 1.20.9 | Added-car driving, original module initialization, videos/cutscene and race controls exercised; final signed app with bundled files also drove and steered an automatic IS300 at 1280x720 |

These checks cover the identified edition and files. They do not establish
support for another release just because it reports the same version number.

The app carries the complete game copy. Besides the checked game files,
everything else in a supplied installation goes in as it is, Windows-only
extras and mods included. From the discs, every other file on them goes in
(AutoRun, DirectX, Support and the rest); a file of the same name with other
contents on a later disc goes into a folder named after that disc, such as
`Disc 2/bin.dat`. Only the four installer archives stay out, because the
game files they hold are in the app unpacked, and so do Finder's `.DS_Store`
files and macOS code (apps and other bundles, Mac programs, scripts and
libraries): the game is Windows files only, so a Mac program hidden in a
downloaded copy never ends up inside the signed app, and the build log names
each one it leaves out. No game file in the app is executable (the game only
reads them). The files from your copy keep their download quarantine, and so do
the files unpacked from a quarantined disc image; only what the build makes
loses it. A damaged or incompatible
required file stops the build instead of producing a partially patched app.

## NFSMW Builder internals

NFSMW Builder runs the same pipeline as `./build.sh` (`tools/build_app.py`),
from a copy of the sources bundled in the app. It keeps its files outside
your game copy:

- Build files and the copied sources:
  `~/Library/Application Support/NFSMW Builder/<version>`, excluded from Time
  Machine. Older versions' folders are removed when a new Builder starts.
- Its own Python (python-build-standalone 3.12, checksum-pinned):
  `~/Library/Application Support/NFSMW Builder/python`.
- Downloads: `~/Library/Caches/NFSMW/downloads`. `./build.sh` keeps its own
  cache in `out/downloads`; set `NFSMW_CACHE_DIR` to share one cache.

Instead of Homebrew's cmake, Boost, xz and Rust, the Builder bundles a
prebuilt innoextract and RTPatch decoder. The release workflow builds them
from the same pinned sources and source edits that `./build.sh` uses
(`tools/build_helpers.py`), for macOS 12, and every file they produce is still
checked against the same SHA-256 pins. Microsoft cabinets are read with the
system `/usr/bin/tar` by both the Builder and `./build.sh`.

## Patches

Patch payloads are downloaded during your build and are not included in this
repository. Exact URLs, sizes and SHA-256 pins are recorded in
`tools/patch_sources.py`.

| Patch | Version and source | Use |
| --- | --- | --- |
| Official update | 1.3, [EA original](https://largedownloads.ea.com/pub/patches/nfsmwpatch1.3.exe), with the checksum-matching [NFSPlanet mirror](https://dl1.nfsplanet.com/nfsmw/patches/nfsmwpatch1.3.exe) as fallback | All modes |
| WidescreenFix | [ThirteenAG's release](https://github.com/ThirteenAG/WidescreenFixesPack/releases/tag/nfsmw), pinned asset 558912001 | Native resolution, aspect, HUD and movie handling |
| Most Wanted HQ | 1.20.9, [author's ModDB download](https://www.moddb.com/downloads/start/233611) | Optional visual assets or full mod mode |

Full HQ selects English, modern shaders, Xbox 360 lighting, standard difficulty
and the original playlist with HQ audio. Movies and in-engine cinematics stay
enabled. It includes native integrations for X360Stuff 4.1, XboxRainDroplets,
Unlimiter 3.3.0.1338, ExtraOptions 10.0.1.1337, XenonEffects, MWFixes,
FEShadows 2.1, HDContentSupport 2.0, HDReflections 2.0, HUDAdapter,
MotionBlurController 1.0.0.100, SpeedReflect 1.2, TexWizard and ZPatchMW.
Visuals-only mode keeps standard gameplay, car list, shaders, audio and videos
while applying HQ world and existing-car visual files.

The build also obtains pinned native innoextract source from its upstream fork.
The required Microsoft D3DX9_26 DLL comes from the verified disc or the HQ
package's Microsoft redistributable. These inputs remain local to the build.

## Checksums and byte sizes

All sizes below are exact decimal byte counts. **None is a checksum or size
of a complete ISO, BIN or CUE file.** Different image containers can hold the
same accepted payload. Folder inputs do not need the disc ZIP files: their
extracted contents are checked directly.

### The executable you supply

You supply **one game copy**, with **one `speed.exe`**. Its normal source is
either the original Disc 1 or an installation updated with EA's official 1.3
patch. These are the two ordinary input versions in the table below. The
builder verifies your copy and prepares the same v1.3 native target from either
one. When building from disc images, it finds the original executable on Disc 1
automatically.

| Your copy | What the builder does |
| --- | --- |
| Original, unpatched USA English Black Edition discs or extracted files | Verifies the original executable and data, then applies official 1.3 |
| The same game data with the official 1.3 patch already installed | Verifies the patched files and prepares the supported runtime |

The following hashes identify the two ordinary source executables:

| Accepted source `speed.exe` | Exact size (bytes) | SHA-256 of the executable file |
| --- | ---: | --- |
| Original USA English Black Edition disc executable (unpatched) | 7250800 | `2cf8bdbf8095fa9e10ea552695404ae9c95b5b0367a7c830520c65a57896220a` |
| Official USA 1.3 replacement | 7254894 | `e8019e0d7b706beba5ec648a50108a9a13346695eba9ebe58b6d796260d3c4eb` |

To check an extracted executable manually on macOS:

```sh
shasum -a 256 "./my-game-copy/speed.exe"
stat -f '%z' "./my-game-copy/speed.exe"
```

An installed game folder has 1,407 required files: the 1,406 game asset
files plus `speed.exe`. Together they are 3,028,017,159 bytes as installed
from the discs, or 3,028,022,871 bytes with the official 1.3 files. The four
disc archives in the next table are 2,245,282,662 bytes together.

### Files stored inside each original disc

**`0compressed.zip` is a file in the root directory of Disc 1.** It is part
of the original Windows installer and contains compressed game files. Your
ISO or BIN image contains this ZIP file as an ordinary file in its disc
filesystem. The ZIP is not a compressed ISO or BIN image.

To identify it, open or mount Disc 1 and look at its top-level files in Finder.
The tested image has the volume label `NFSMW_DISC1` and a file named
`0compressed.zip`. Discs 2, 3 and 4 similarly contain `1compressed.zip`,
`2compressed.zip` and `3compressed.zip` at their top level. The original
numbering starts at zero, although the physical discs are numbered 1 through 4.

**Give the builder all four disc images, or a folder containing them.** The
builder opens the images, finds these files, verifies their checksums and
extracts their game files automatically. You do not need to open or extract
the ZIPs yourself. For an already extracted game folder, these ZIPs are not
needed; the builder checks the individual game files instead.

Each checksum below covers only the named ZIP file **inside** its disc. The
volume labels are identifiers observed on the tested discs; the actual
compatibility check uses the archive filenames, sizes and contents. After
extraction, the builder also checks every required game file separately.

| Original disc | Tested ISO volume label | File at the disc's top level | Exact size of that file (bytes) | SHA-256 of that file |
| --- | --- | --- | ---: | --- |
| Disc 1 | `NFSMW_DISC1` | `0compressed.zip` | 612595273 | `d3a3179f4b794bab7cf633b1313b597d40934bb17a83d3e02b91af368624ee99` |
| Disc 2 | `NFSMW_DISC2` | `1compressed.zip` | 731641113 | `1ae6c9410f726afeec9a27fb8e9abd5864f53849eb65c2187f6747893ac7dd97` |
| Disc 3 | `NFSMW_DISC3` | `2compressed.zip` | 731635509 | `3fb6436c719cb01ec7002df41413dd163f57afff80f9cfb8f7e2c1c31f4c616c` |
| Disc 4 | `NFSMW_DISC4` | `3compressed.zip` | 169410767 | `b77b352d5cfa5ceae2b103d7989ed2ac7a86c58f430a3335687fb82b8723ee7a` |

### Downloaded patches

These pins cover the complete downloaded files, before extraction or decoding.
The official download is an EXE container; the other two downloads are ZIPs.

| Downloaded file | Exact size (bytes) | SHA-256 of the downloaded file |
| --- | ---: | --- |
| `nfsmwpatch1.3.exe` | 12777356 | `4c858e9b63ae2f856af7f1c090d5ce3d8c75246e9c0f7018ff57efb87addd0ef` |
| `NFSMostWanted.WidescreenFix.zip` | 8911715 | `7be912197ac19134d5a64dfe61225e4ef85d612c4f64b96045727c3bf6735df4` |
| `MW_HQ_1.20.9.zip` | 3337473092 | `1ff919737829ca46179c90740d32f6fed6797ad6b88a8daeaa6ecf255d184963` |

### Internal files the builder produces

The **6,029,312-byte runtime** is an intermediate file produced by this
project. It is the file used to translate the game into ARM64, with the
original v1.3 resources restored. It represents the prepared v1.3 code image,
rather than another retail release. You do not need to obtain or select this
file. The input checker also recognizes its exact bytes when reusing an older
locally prepared game folder.

Full HQ has a separate game/resource image supplied by the automatically
downloaded HQ package. It provides the selected HQ resources. These internal
files are created in the private build copy; your original copy is unchanged.
All three launcher modes use the supported v1.3 native game code.

| Internal build file | Purpose | Exact size (bytes) | SHA-256 of the file |
| --- | --- | ---: | --- |
| `.nfsmw/runtime.exe` | Canonical v1.3 input for ARM64 translation | 6029312 | `80774c2e5d619b4f120b48d4462896fd504c263399d203a238769cffde1d253c` |
| `.nfsmw/full/speed.exe` | HQ 1.20.9 game/resource image | 5992448 | `8393f3487e3e024d6c2196d8adcd3f5b1b38077a893d9161a6f9ac61d587fa19` |

## How native is it?

The build translates supported x86 game and D3DX instructions into C, then
Apple Clang compiles that C into an ARM64 Mach-O executable. Generated game
code comes from your verified files during the build. The repository contains
the translator, handwritten runtime adapters and metadata rather than
decompiled EA functions.

This is ahead-of-time binary translation, not a source-level rewrite. It keeps
the original 32-bit memory layout, register and flag state, x87 behavior and
calling conventions where the original code requires them. Native adapters
implement Win32, DirectInput and DirectSound calls. Direct3D 9 resources,
rendering state and shaders are translated to Metal. Cocoa supplies the
launcher and window, and CoreAudio supplies sound output. The game does not
run through Wine, Rosetta or a runtime x86 interpreter.

Identical translated pixel shaders share a compiled Metal function. Extra
shader variants without alpha testing compile only when a draw needs them,
reducing the work before the first game frame.

Full HQ combines handwritten native adaptations with ahead-of-time compilation
of the original supplied ASI modules. The build runs bounded headless native
initializers to derive finite code-patch states, then compiles guarded ARM64
variants. Original module writers perform those writes; preparation models
only the host interfaces needed to reach them without a live race or graphics
device. The original audio banks are also inspected at build time to prepare
native templates for their generated callbacks. An unknown code state stops
with a diagnostic and requires a native rebuild; it never falls back to
interpreting or executing x86 code.

The supported canonical runtime is reconstructed locally from the verified
HQ code image and official 1.3 resources. Its SHA-256 is
`80774c2e5d619b4f120b48d4462896fd504c263399d203a238769cffde1d253c`.
Standard and visuals-only modes use original shader resources. Full HQ uses
its selected original mod resources and compiled modules.

Runtime patch targets use an index instead of scanning the complete patch list
on each translated DLL call. A hidden 1080p HQ visuals comparison on an M1 Pro
reduced guest CPU time per frame from 6.86 ms to 5.83 ms in the same stationary
race scene. This is a CPU measurement, not a sustained driving FPS result;
see `docs/performance.md` for the workload and limits.

## What has been played

- Original menus, profile creation and reload, Quick Race, and the opening
  Career sequence have been exercised.
- Driving, steering, pause, restart and return to the menu work in native runs.
- Music, engine and menu audio, attract video, opening story video and the
  following in-engine cutscene have been verified.
- The launcher provides 4:3, 16:9, 16:10 and other supported resolutions.
- Keyboard and game-controller input use native macOS interfaces.

## Limitations

This remains an experimental port. A complete Career playthrough, every car
and track, and every controller have not been tested. Full HQ is demanding;
the opening cutscene and driven races in development tests ran at roughly
18-31 FPS at 1920x1080. Network play is disabled.
The shader-ID collision responsible for black water has a tested Metal fix;
a clear view of the repaired water surface in a live race is still unverified.

## How it was made

The recompilation was done by an AI coding agent under my direction. It adapted the x86-to-C recompiler to this game, wrote the Mac runtime (Metal graphics, sound, input) and the Builder, and checked the result with scripted test runs. The plans it worked from are in [`docs/superpowers`](docs/superpowers).

## Legal and notices

The donor project's personal-use terms are preserved in `LICENSE`.
Additional notices are in the `third_party` directory. The app you build
contains your game files and locally generated game code.
