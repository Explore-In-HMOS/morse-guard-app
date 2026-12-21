# MorseGuard App

HarmonyOS smart watch game about Morse code. The watch vibrates the pattern of a random letter and the player picks the right one of two letters. A correct answer gives 10 points, a wrong one takes 2, and 100 points opens the win page. The pattern can be replayed. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `NavPathStack` with `NavDestination` pages |
| SDK | HarmonyOS 5.0.0(12), compatible (`build-profile.json5`) |
| Kits | `@ohos.vibrator`, Crypto Architecture Kit (`cryptoFramework.createRandom`), ArkUI, Sensor Service Kit (`SensorService.ets`, unused), Ability Kit, Performance Analysis Kit |
| Permissions | `ohos.permission.ACCELEROMETER`, `ohos.permission.ACTIVITY_MOTION`, `ohos.permission.GYROSCOPE`, `ohos.permission.READ_HEALTH_DATA`. `ohos.permission.VIBRATE` is missing (see below) |
| Bundle name | `com.hmosdemos.wearable.morse_guard_app` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/HomePage.ets` | Start page loaded by `EntryAbility`; provides the `pages` stack |
| `entry/src/main/ets/pages/GamePage.ets` | Rounds, two options, score, replay, restart |
| `entry/src/main/ets/pages/WinPage.ets` | Final score and Play Again |
| `entry/src/main/ets/services/MorseEngine.ets` | A to Z Morse table, random letter, distractor with the same pattern length |
| `entry/src/main/ets/services/PatternPlayer.ets` | Plays a pattern: dot 120 ms, dash 360 ms, gap 120 ms |
| `entry/src/main/ets/services/HapticService.ets` | `vibrator.startVibration` wrapper, correct and wrong feedback |
| `entry/src/main/ets/services/SensorService.ets`, `components/DotDashPad.ets`, `util/PermissionsUtil.ets` | Not referenced by the pages |

## Known gaps in the code

- Vibration is the core of the game, but `module.json5` does not declare `ohos.permission.VIBRATE`, which `startVibration` requires. `HapticService` only logs the error.
- There is no `Navigation` component and no route map, although the pages call `pushPathByName`. A `NavPathStack` needs a `Navigation` host to show its destinations.
- `randomNumber` divides a byte by 255, so it can return exactly 1 and index past the end of the array. Divide by 256.
- The four declared permissions are only relevant to the unused sensor code.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later (the README names 5.1.0.842); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a physical watch; the game depends on vibration. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
