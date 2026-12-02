# Building GalaxyPad

Players should use [PadMint](../README.md#get-galaxypad). Developers can run the
same recipe from a clean checkout without a game image, private AOT module or PGO
cache. Use an Apple silicon Mac, full Xcode 26+ with its iOS platform, CMake and
Ninja. See [contributing](../CONTRIBUTING.md) for review requirements.

## Build from source

Run from the repository root:

```sh
bash scripts/bootstrap-dependencies.sh
GALAXYPAD_IOS_SDK=iphoneos bash scripts/build-ios-simulator-core.sh
GALAXYPAD_IOS_SDK=iphoneos bash scripts/build-ios-engine.sh
GALAXYPAD_IOS_SDK=iphoneos bash scripts/build-ios-simulator-app.sh
bash scripts/package-padmint-ipa.sh GalaxyPad.ipa
```

The unsigned IPA is personal. Sign and install it with your sideloading tool.
The build still links ModernGekko's core for app startup and import support, but
omits the Old engine game module. See [dependencies](DEPENDENCIES.md) and
[deprecation scope](OLD-ENGINE-DEPRECATION.md).

For source checks, `bash scripts/bootstrap-dependencies.sh --sources-only`
prepares galaxypad-engine, ModernGekko, RecompCore and DolRecomp without the
third-party build libraries. Then run `bash scripts/check-repository.sh`.
`--references` also prepares optional SunPad, Petari and template references.

Configured minimums are iOS/iPadOS 16 and macOS 14 for the Mac development app.
They are not a tested-device compatibility matrix. The historical Old engine
[mobile build/staging instructions](INSTALL_IPAD.md#historical-old-engine-development-workflow)
and [module coverage](EXECUTABLE-COVERAGE.md) retain their own private-input
and identity checks. A Simulator package is not a device IPA. Do not bypass
input guards or combine mismatched runtime/module artifacts.

**Install on iPad.command** is a historical Old engine development helper. It is
not the installer or export path for the current PadMint build.

## Game data in a checkout

Supply your own authorized local image. Keep images in ignored `ref/`, and keep
extractions, generated modules, saves and runtime evidence in ignored local
storage. Never commit those files.

The app's game-data import validates identity and doesn't accept arbitrary games.
Import requires at least 9 GiB available for the private image copy, extraction
and headroom. Existing data and saves are not counted as reclaimable space.

For a private self-contained **Old engine** Simulator bundle, stage the built host and module
with `GALAXYPAD_IOS_SDK=iphonesimulator bash scripts/stage-private-ios-device.sh APP_PATH`.
Despite its historical name, this script validates either SDK explicitly, and its
default remains device staging. Sign the copied Simulator module and then the
copied app ad hoc before installation. Staging alone does not sign or install.
Import, data removal and saves are separate responsibilities. Read
[save and NAND handling](SAVE-AND-NAND.md) before changing local data.
The desktop development package uses its prepared local module/data workflow,
which does not imply mobile import or packaging acceptance.

Avoid concurrent game or Simulator workloads during performance measurements. Do not erase a
Simulator or replace a save merely to resolve a launch problem.

## Validation

`bash scripts/check-repository.sh` runs repository checks. The local repository
suite still stops at a host-counter probe on the maintainer's Mac, and the
complete suite passes in CI. UIKit checks are separate:
`bash tests/run-mobile-ui.sh BOOTED_SIMULATOR_UUID` requires exactly one
already-booted Simulator and installs an isolated test app. Passing these checks
does not prove game completion, smooth presentation, audio, or device readiness.

## Developer troubleshooting

**Input appears frozen:** diagnostic desktop profiles can disable background
input. Do not repeatedly send inputs without checking the visible game state.

**Build rejects a hash:** check the exact pinned input and artifact provenance.
Do not disable the guard or substitute a different revision.

**Storage pressure:** `generated/` contains large local build and evidence files.
Inventory exact paths first, and preserve active packages, source images and saves.
No blanket cleanup command is recommended.

## Project map

| Path | Purpose |
| --- | --- |
| `apple/ios/` | Native mobile host, Metal view, active `GalaxyPadGameOverlay.mm` and menu adapters |
| `apple/shared/` | Input, settings, diagnostics and shared integration |
| `config/` | Exact disc identity and pinned dependencies |
| `patches/` | Explicitly opt-in experiments. Normal dependency changes live in forks |
| `scripts/`, `tests/` | Build, audit and regression tools |
| `docs/` | PRD, goal loop, evidence and handoffs |
| `ref/ModernGekko/` | Pinned runtime fork, with nested RecompCore and DolRecomp dependencies |
| `ref/galaxypad-engine/` | Pinned MacioGalaxy/Petari New engine |
| Other `ref/` paths, `generated/` | Local references/data and build/runtime artifacts |

## Contribution boundaries

Follow [CONTRIBUTING](../CONTRIBUTING.md) and the repository's [agent instructions](../AGENTS.md).
Changes should be small and explainable, with regressions for behavioral fixes and
the full source suite passing. Record visible results and known failures, not just
counters or successful builds. Runtime/compiler changes belong in the maintained
forks, and new releases require recorded build inputs and artifact identities.
Preserve upstream notices and license obligations when adapting code. Do not
include retail content, generated game code, modules, or saves. Only submit
screenshots you are authorized to share.
