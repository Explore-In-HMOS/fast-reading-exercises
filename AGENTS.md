# Fast Reading Exercises

HarmonyOS smart watch app with four speed-reading exercises behind a splash and a landing menu: Find the Letter (spot target letters in a grid, levels raise grid size and pace), Reading Accelerator (a fixed English text auto-scrolls word by word every 300 ms), Schulte Table (tap numbers in order on a 3x3 to 5x5 grid against a timer), and Similar Words (find the pair whose words differ, with time, streak and level bonuses). Each exercise is its own HAR module. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` in `entry` and the feature HARs |
| Language | ArkTS with ArkUI, Stage model, one `Navigation` in `entry` with a `navDestination` builder; the stack is provided as `pageInfos` |
| SDK | HarmonyOS 6.0.0(20), compatible (`build-profile.json5`) |
| Kits | ArkUI only (plus Performance Analysis Kit `hilog` in `Logger`) |
| Permissions | None |
| Modules | `entry` (HAP); HARs `feature_splash`, `feature_landing`, `feature_findtheletter`, `feature_readingaccelerator`, `feature_schultetable`, `feature_similarwords`, `commons_library` (`Logger`) |
| Third-party packages | None; HARs are linked with `file:` paths |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/NavigationRouter.ets` | Start page: `Navigation` host, pushes `SplashPage`, maps route names to the HAR pages |
| `feature_splash/src/main/ets/SplashPage.ets` | Splash, then pushes `LandingPage` |
| `feature_landing/src/main/ets/LandingPage.ets` | Exercise menu |
| `feature_findtheletter/src/main/ets/LetterFindingPage.ets`, `LetterFindingLogic.ets`, `LetterCell.ets` | Find the Letter |
| `feature_readingaccelerator/src/main/ets/ReadingAccelerator.ets`, `ReadingAcceleratorLogic.ets` | Reading Accelerator (text hard-coded in the logic class) |
| `feature_schultetable/src/main/ets/SchulteTablePage.ets`, `SchulteTableLogic.ets` | Schulte Table, level settings in `calculateLevelSettings` |
| `feature_similarwords/src/main/ets/SimilarWordsPage.ets`, `SimilarWordsLogic.ets` | Similar Words |
| `<feature>/Index.ets` | Each HAR exports its page component |
| `<feature>/src/main/resources/base/profile/router_map.json` | Route entries per HAR; routing actually goes through `NavigationRouter.routerMap` |

## How it is wired

- Each exercise keeps its state in a `*Logic` class and the page only renders it; levels, timers and scoring live in the logic class.
- A new exercise needs a HAR with an `Index.ets` export, a `file:` dependency in `entry/oh-package.json5`, a module entry in `build-profile.json5`, a branch in `NavigationRouter.routerMap` and a menu item in `LandingPage`.
- Clear `setInterval` timers when a page disappears (`stopReading` in Reading Accelerator).
- No data is persisted; scores reset when the page is left.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later (the README names 5.1.0.842); the first sync runs `ohpm install` and links the HARs.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
