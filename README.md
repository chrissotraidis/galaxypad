# GalaxyPad

<p align="center">
  <img src="apple/ios/Assets.xcassets/AppIcon.appiconset/AppIcon.png" width="128" height="128" alt="GalaxyPad app icon">
</p>

<p align="center">
  <img alt="iOS and iPadOS 16+" src="https://img.shields.io/badge/iOS%20%2F%20iPadOS-16%2B-0A84FF?logo=apple">
  <img alt="Metal renderer" src="https://img.shields.io/badge/renderer-Metal-5E5CE6">
  <img alt="Native decompiled game code" src="https://img.shields.io/badge/game%20code-native%20decompilation-FF9F0A">
  <img alt="Experimental" src="https://img.shields.io/badge/status-experimental-FFD60A">
  <img alt="Game data not included" src="https://img.shields.io/badge/game%20data-not%20included-FF453A">
  <a href="https://github.com/chrissotraidis/padmint"><img alt="Build GalaxyPad with PadMint" src="https://img.shields.io/badge/PadMint-build%20your%20own-3EB489"></a>
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the GalaxyPad Discord" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

**Super Mario Galaxy on iPhone and iPad, running the game's decompiled code natively.**
GalaxyPad brings touch controls, controller support, a gyro cursor, Smooth Motion
and on-device game import to Super Mario Galaxy. Supply your own supported copy
of the game.

GalaxyPad's **New engine** is a maintained port of
[MacioGalaxy](https://github.com/classicrob/MacioGalaxy), built on the
[Petari decompilation](https://github.com/SMGCommunity/Petari). The game code is
compiled directly for Apple silicon and renders with Metal. GalaxyPad provides
the iPhone and iPad app and adapts [SunPad](https://github.com/chrissotraidis/sunpad)'s
touch controls, layout editor and menu for Galaxy. On the owner's iPhone 14, the
New engine runs at about 60 FPS.

The deprecated **Old engine** used ModernGekko, DolRecomp and a Dolphin-derived
runtime for ahead-of-time recompilation. Its source and the Mac development app
remain available, but PadMint's iPhone/iPad builds contain no Old engine game
module. See [engine differences](docs/OLD-ENGINE-DEPRECATION.md),
[full credits](CREDITS.md) and the [pinned dependency graph](docs/DEPENDENCIES.md).

> [!NOTE]
> **AI disclosure:** GalaxyPad uses substantial AI assistance for code, tests,
> documentation, debugging and maintenance. Some support replies and maintenance
> tasks are automated. There is no audited percentage of AI-generated code.
> Build, test and device records describe what was checked. This disclosure
> concerns GalaxyPad's workflow, not the authorship of its upstream projects.

## Get GalaxyPad

The [releases page](https://github.com/chrissotraidis/galaxypad/releases/latest)
publishes the recipe PadMint follows, with no prebuilt app.
[PadMint 0.5.2 or newer](https://github.com/chrissotraidis/padmint/releases/latest)
builds GalaxyPad for iPhone and iPad on your own Apple silicon Mac and selects the
latest release automatically.

**No Mac?** You can build the iPhone and iPad app on GitHub's free Mac from Windows,
Linux or any computer with a web browser. Follow
[PadMint's steps](https://github.com/chrissotraidis/padmint#no-mac-build-on-githubs-mac).

1. Install [Xcode](https://apps.apple.com/app/xcode/id497799835) 26 or newer with
   its iOS platform, and open it once. Select that Xcode in **Settings → Locations →
   Command Line Tools**. Command Line Tools alone are not enough.
2. Start PadMint, choose **GalaxyPad** and **iPhone / iPad**. The first build
   downloads its sources and tools and takes a while. It needs about 20 GB free.
3. Install the `.ipa` PadMint makes with AltStore, SideStore or Sideloadly.
   Updating? Install it over your existing GalaxyPad with the same tool and Apple ID
   to keep your saves. Don't uninstall first.
4. Open GalaxyPad, tap the three-dot menu → **Game Data & Saves** → **Import or
   Reimport Game Data**, and choose your own Super Mario Galaxy (USA, RMGE01
   revision 0) WBFS image from Downloads, iCloud Drive or another Files location.
   Download it locally first. It doesn't need to be in the GalaxyPad folder.
   Keep at least **9 GiB free on the device** for import, and open GalaxyPad
   again when it says so.

The first time the game starts, it prepares its shaders for a few minutes. Tap to
start sooner and the rest finishes in the background. See the
[installation guide](docs/INSTALL_IPAD.md) for first launch and safe updates.

The IPA PadMint makes contains game code built for you. Keep it for yourself.

## Current status

**GalaxyPad 0.2.4 (build 7220)** is the current release. When iPadOS shows
GalaxyPad on a TV or monitor as an extended display, the game now comes up the
right way up and fills the screen. It was tested in November 2026 on an iPad Pro
connected to a 1280×720 TV with a controller: installed over the previous build
with saves kept, opened from PadMint and played.

0.2.3 brought the touch controls back on demand while a controller is connected.
**Show Touch Controls** leads the ⋯ menu whenever they are hidden, and
**Controls → Touch → Auto-hide Touch Controls with Controller** turns auto-hide
on or off. Only the player 1 controller hides them. Earlier releases added the
Files folder and direct file picker (0.2.2) and paused the game and audio while
GalaxyPad's menus are open (0.2.1).

| Area | Current result |
| --- | --- |
| Engine | MacioGalaxy/Petari native game code. The New engine is the default since 0.2.0 |
| Performance | About 60 FPS observed on the owner's iPhone 14, and 120 FPS presentation with Smooth Motion on the owner's ProMotion iPad Pro. Not an every-device or full-game guarantee |
| Controls | Touch controls, controller mapping, gyro cursor and editable touch layouts |
| Update | Install in place with the same sideloading tool, Apple ID and bundle identifier. Saves were verified unchanged on both test devices |
| Remaining checks | Full-game completion, hands-on verification of the menu repair, and an iPad Simulator overlap check involving the hidden 1 button |

Device installation and automated tests are not full gameplay acceptance. See the
[0.2.4 release notes](https://github.com/chrissotraidis/galaxypad/releases/tag/v0.2.4),
[0.2.3 release notes](docs/RELEASE-0.2.3.md), [0.2.0 device evidence](docs/RELEASE-0.2.0.md#what-was-tested),
[current status](docs/STATUS.md) and the [documentation index](docs/README.md).

## Frequently asked questions

<details>
<summary><strong>Is this native recompilation or emulation?</strong></summary>

The current iPhone/iPad build compiles the game's decompiled source directly
into native ARM64 code, through MacioGalaxy and Petari, and renders with Metal.
It does not run the game's PowerPC instructions through a Wii CPU emulator.

The deprecated Old engine uses **ahead-of-time recompiled game code on a
Dolphin-derived compatibility runtime**. Its graphics, audio, memory and timing
model, interpreter fallbacks and generated module belong to that older path and
do not describe the New engine's gameplay. See [credits](CREDITS.md).

</details>

<details>
<summary><strong>Which game image do I need?</strong></summary>

Your own legally obtained **Super Mario Galaxy USA (`RMGE01`), revision 0**, as a
single-disc WBFS image. The importer validates supported executable content and
allows compatible differences in container layout. Other regions and revisions,
ISO and split or multidisc WBFS are not supported. The canonical development
image is pinned in [disc identity](config/galaxypad-disc.json), and the
[validation policy](docs/DISC-IDENTITY.md) explains why a different hash alone
proves neither compatibility nor incompatibility.

No game image, extracted assets or save is included, and GalaxyPad does not
download games.

</details>

<details>
<summary><strong>Is there a prebuilt IPA?</strong></summary>

No. PadMint builds your own copy on your Mac or on GitHub's free Mac. See
[Get GalaxyPad](#get-galaxypad).

</details>

<details>
<summary><strong>Does it run at 60 FPS?</strong></summary>

The owner reports smooth gameplay on iPhone 14, and the New engine has recorded
about 60 FPS there. The owner's ProMotion iPad Pro also runs with **Smooth Motion**,
which provides 120 FPS presentation. These are results from specific devices and
scenarios, not a guarantee for every phone, level or thermal condition. See the
[0.2.0 device evidence](docs/RELEASE-0.2.0.md#what-was-tested).

The 33–53 FPS iPhone measurements in September's performance logs describe the
Old engine. They are kept as historical research.

</details>

<a id="controls-and-the-three-dot-menu"></a>
<details>
<summary><strong>How do controls and Pull Stars work?</strong></summary>

Movement and pointer aim are separate. Aim at a Pull Star until the hand cursor
appears, then press and hold A. On the default controller mapping, right shoulder
also provides A so your thumb can stay on the aiming stick, and right trigger
provides B. Touch controls can be moved and resized in **Controls → Touch Control
Settings… → Move controls**.

Touch + and controller Menu / Start open Galaxy's original pause menu. Its options
depend on the scene, and supported levels offer a return to the Observatory. Xbox
View/Select separately freezes and resumes the app. The ⋯ menu holds Display,
Controls (including Gyro Cursor), Audio, Game Data & Saves, Engine, Help & Feedback
and Stop Game. See [Input and pointer](docs/INPUT-AND-POINTER.md) for the full
menu guide, mappings and tested behavior, and [gyro cursor](docs/GYRO-CURSOR.md).

</details>

<details>
<summary><strong>Will updates preserve my save?</strong></summary>

Install updates in place with the same sideloading tool, Apple ID and bundle
identifier. Uninstalling the app can remove its local data. Back up saves before
changing installation or signing. See [save and NAND handling](docs/SAVE-AND-NAND.md).

</details>

<details>
<summary><strong>Gameplay is slow or input seems frozen. What can I check?</strong></summary>

**Slow gameplay or cutscenes:** first-run shader preparation may still be in
progress. When reporting, include your device, OS, version, engine, scene, render
resolution and Smooth Motion setting. The September experiments in
[performance notes](docs/PERF.md) concern the Old engine and are not tuning
instructions for the current release.

**Input appears frozen:** confirm the game has focus, the menu or layout editor
is closed, and controls are enabled.

</details>

## Report a problem

Open the three-dot menu → **Help & Feedback → Report a Problem…**, describe the
issue, and review the GitHub draft with its device, build and runtime context.
**Open GitHub Draft** opens GalaxyPad's issue form for you to review and submit.
Include the scene, the steps to reproduce, and whether audio slows with the picture.

Diagnostic logs are optional and off by default. Turn on **Help & Feedback →
Detailed Performance Logging (Next Launch)**, restart as requested, review the
report, and use **Share Diagnostic Log** to save a copy to attach to the issue.
Nothing is uploaded or submitted automatically. The
[issue tracker](https://github.com/chrissotraidis/galaxypad/issues) is public, and
a GitHub account is required to submit an issue.

Never attach game images, extracted data, saves, private paths, captured game
media or signing material.

## Build and contribute

Developers can run PadMint's recipe from a clean checkout on an Apple silicon Mac
with full Xcode 26+, CMake and Ninja, without a game image. Runtime and compiler
changes belong in the maintained forks, and `main` takes pull requests with
passing `source-checks` and `ios-build` statuses. Before a pull request, run:

```sh
bash scripts/bootstrap-dependencies.sh --sources-only
bash scripts/check-repository.sh
```

[Build instructions](docs/BUILDING.md) · [Contributing](CONTRIBUTING.md) ·
[Agent instructions](AGENTS.md) · [Dependencies](docs/DEPENDENCIES.md) ·
[Publication scope](docs/RIGHTS-STATUS.md)

## Community and support

[Join the Discord](https://discord.gg/xwHfUD2bxW) for help and news. It is one
community for GalaxyPad and its sibling projects, such as KartPad, BlueWake and
MeleePad. Ask about setup and installing, share how it runs on your device, and
hear about new releases first.

Found a bug? [Open an issue](https://github.com/chrissotraidis/galaxypad/issues)
with your device, its OS version and the steps that led to it.

## License

GalaxyPad's GPL-3.0-or-later integration code is distributed under the
accompanying [LICENSE](LICENSE). Other upstream files retain their own licenses.
GalaxyPad builds on MacioGalaxy and Petari for the New engine, SunPad for Apple
integration, ModernGekko/RecompCore/Dolphin and DolRecomp for the Old engine,
and WIT for developer image tooling. Exact upstream URLs and revisions are
recorded in the [dependency lock](config/dependencies.lock.json). See
[credits](CREDITS.md) and [third-party notices](THIRD-PARTY-NOTICES.md). This
README is not a distribution license. Consult [RIGHTS-STATUS](docs/RIGHTS-STATUS.md)
before any publication.

## Legal

GalaxyPad is an unofficial, fan-made project. It is not affiliated with,
endorsed by, or sponsored by Nintendo. Super Mario Galaxy and related names and
marks are trademarks of Nintendo (and their respective owners). This repository
contains no game data, disc images, or extracted assets. To use it, you need
your own legally obtained copy of the game, and you build it yourself on your
own machine. Please don't share game files or builds made from them.
