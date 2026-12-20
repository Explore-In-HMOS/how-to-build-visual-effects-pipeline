# How to Build Visual Effects Pipeline

HarmonyOS smart watch codelab that composes a small weather tile (gradient sky, sun, mountains, ground, a "21C" reading) with ArkGraphics2D `drawing` effects in stages. Six chips switch the preview: Base (`ShaderEffect` linear gradient), Tint (`ColorFilter` matrix), Blur (`ImageFilter` blur on the grouped artwork layer), Glow (`MaskFilter` outer blur halo), Shadow (`ShadowLayer` on the `TextBlob` reading) and Final (all of them). A text panel below explains the active stage. Drawing runs in a custom `RenderNode` mounted through a `NodeController`. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | ArkGraphics 2D (`drawing`, `common2D`), ArkUI (`NodeController`, `RenderNode`, `FrameNode`) |
| Permissions | None |
| Third-party packages | None |
| Tested on | Huawei Watch 5 (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Title, preview, stage chips, explanation; holds `selectedStage` |
| `entry/src/main/ets/components/EffectsPreview.ets` | `NodeContainer` wrapper; pushes stage changes to the controller |
| `entry/src/main/ets/components/StageChip.ets`, `EffectExplanation.ets` | Chip button and stage description card |
| `entry/src/main/ets/render/VisualEffectsNodeController.ets` | Creates the root `FrameNode` and the render node, forwards `update(stageId, settings)` |
| `entry/src/main/ets/render/VisualEffectsRenderNode.ets` | `RenderNode.draw` calls the pipeline with the canvas and pixel size |
| `entry/src/main/ets/render/EffectsPipeline.ets` | All drawing: per-stage branching, shader, tint, blur layer, glow, text shadow |
| `entry/src/main/ets/model/EffectStage.ets` | `EffectStageId`, `EFFECT_STAGES` (label, module name, summary) |
| `entry/src/main/ets/model/EffectSettings.ets` | `DEFAULT_EFFECT_SETTINGS`: preview size (144 vp), blur and glow sigma, tint matrix, ARGB palette |

## How the pipeline works

- `EffectsPipeline.draw` clears to the screen color, draws the tile with flags (tinted, shadow, blurred) chosen by stage, then adds the glow for Glow and Final. A new stage needs an enum value, an `EFFECT_STAGES` entry and a branch in `draw`.
- The blur is applied to one grouped artwork layer through a brush `ImageFilter`, so sun, mountains and ground blur together without moving.
- `ShadowLayer` only affects text, which is why the Shadow stage targets the "21C" reading.
- Colors are ARGB numbers (`0xAARRGGBB`); the tint matrix is 4x5.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
