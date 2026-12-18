# VODKA M1 Light

Experimental source patch for [VODKA for macOS 0.7.7](https://github.com/mathiash98/vodka-macos/tree/b6791c379ffcee1f2791a738a9ad370e732dcdc0). On an **M1 Pro with 16 GiB**, this let us reach the game world with visible characters and surroundings while hardware ray tracing was disabled. Stalls and lighting errors remain. Other chips, including M2, are untested.

This repository contains a [Rust and HLSL patch](VODKA-M1-Light.patch) and an optional [7 GiB Performance preset](performance-7g.env). You need your own game files and tools. No game data, saves, compiled shaders, binaries or Apple runtime files are included.

## What changes

Turning off RT alone still left a shader compilation failure on our machine. The patch adapts two techniques from WinMac to the VODKA renderer.

- **64-bit image atomics** — `LARP_ATOMIC_LOCKS=1` uses a table of 32-bit locks on Metal. Lock acquisition has a bounded retry count, so contention can still affect rendering.
- **Fallback lighting** — `LARP_AMBIENT=1` with `LARP_RT=off` adds a diffuse light pass with depth-based occlusion and limits reflection history. It approximates indirect lighting. Expect differences in shadows, reflections and interiors.

Both changes are opt-in. The 7 GiB preset also uses existing VODKA controls for texture storage, streaming, MetalFX upscaling and frame interpolation. The card budget is a target. Total memory use can exceed it.

## Apply to a clean checkout

Start in an empty directory. Use the pinned revision because the patch depends on the shader emitter and GPU bindings at that commit. The clone option preserves an upstream file with mixed line endings and only affects this checkout.

```sh
git clone https://github.com/hike05/vodka-macos-m1-patch.git
git clone -c core.autocrlf=false https://github.com/mathiash98/vodka-macos.git
cd vodka-macos
git switch --detach b6791c379ffcee1f2791a738a9ad370e732dcdc0
git apply --check ../vodka-macos-m1-patch/VODKA-M1-Light.patch
git apply ../vodka-macos-m1-patch/VODKA-M1-Light.patch
```

## Build and try the preset

Follow the pinned [macOS build requirements](https://github.com/mathiash98/vodka-macos/blob/b6791c379ffcee1f2791a738a9ad370e732dcdc0/README.md#requirements-and-downloads) for the x64 Wine and Rosetta route. This experiment targets Macs outside upstream's hardware RT requirement. We used Wine 11, Rosetta 2 and D3DMetal 4.0 beta 4. Back up your saves first.

From the patched `vodka-macos` directory, set the three paths below for your installation. This example uses a standalone x64 Wine tree. Keep the same terminal open for the next step. Setup builds the upstream `macdev` profile and prepares a separate runtime directory without starting the game.

```sh
export WINE="/path/to/wine/bin/wine"
export VODKA_GPTK_LIB="/path/to/redist/lib"
export VODKA_GAME="/path/to/game_scarlett_master.exe"
export LARP_MACOS_HOME="$HOME/.cache/vodka-m1-light"
export WINEPREFIX="$LARP_MACOS_HOME/wineprefix"
VODKA_PROFILE=macdev ./start-macos.sh --setup --wine "$WINE" --gptk "$VODKA_GPTK_LIB" "$VODKA_GAME"
```

The following command **starts the game**. It uses the Series S profile, a 7,168 MiB card budget, a 1,280 MiB streaming budget and 1280×720 windowed output. The `dlss` setting names select the NGX path that D3DMetal mapped to MetalFX in our test.

```sh
(
  set -e
  . ../vodka-macos-m1-patch/performance-7g.env
  tools/macos/vodka.sh run --console series-s --card-budget 7168 \
    --stream-budget 1280 "$VODKA_GAME" --execute -- -skipToIIS
)
```

Look for `Metal: emulating 64-bit image atomics with 32-bit locks` and `ambient light: diffuse pass recorded` in the output. For interpolation, check for `macOS frame interpolation succeeded` with `backend="MetalFX"`.

## What we measured

In a single M1 Pro run, intervals with frame generation active totalled 363 seconds. The log counted **12.9 rendered FPS** and **25.7 FPS including generated frames**, calculated from frame totals divided by elapsed time. This selection excludes intervals with zero generated frames, so it can miss stalls. The counter alone cannot confirm smooth movement or input responsiveness. We saw freezes and memory pressure. The 30 FPS setting is a cap.

## Undo

Quit the game. With no further edits to the patched files, run these commands from the same source directory. Rebuild before using the unpatched version. The separate runtime directory and saves stay in place.

```sh
git apply --reverse --check ../vodka-macos-m1-patch/VODKA-M1-Light.patch
git apply --reverse ../vodka-macos-m1-patch/VODKA-M1-Light.patch
git status --short
```

## Credits and license

- [VODKA](https://github.com/skuza-oss/vodka) and its contributors, including the earlier compatibility layer projects credited [upstream](https://github.com/mathiash98/vodka-macos/blob/b6791c379ffcee1f2791a738a9ad370e732dcdc0/README.md#license-and-credits).
- [mathiash98/vodka-macos](https://github.com/mathiash98/vodka-macos/commit/b6791c379ffcee1f2791a738a9ad370e732dcdc0) for the macOS port and build tools.
- WinMac contributors and [Dhwaj1108/WinMac-16GB](https://github.com/Dhwaj1108/WinMac-16GB/tree/c5e5aa9f6ff596ead3bf9637c83151fe4a88ffa1) for the original lighting and atomic emulation implementations.

Independent experiment. See [NOTICE](NOTICE) for the adapted files and [LICENSE](LICENSE) for GPL-3.0-or-later terms.
