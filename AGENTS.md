# GyroLight

SportWatch codelab that maps arm tilt to a gray level. One page reads the accelerometer and changes its background from black to white; it also shows the brightness value, the angle value and a Reset button. Despite the name, it does not use the gyroscope, and it changes the background color, not the screen brightness. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, FA model). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS 5.0.0(12), target and compatible (`build-profile.json5`) |
| System modules | `@system.sensor` (`subscribeAccelerometer`, `unsubscribeAccelerometer`) |
| Permissions | `ohos.permission.ACCELEROMETER`, `ohos.permission.GYROSCOPE` (declared, not used by the code) |
| Tested on | SportWatch devices listed in the README: Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/js/MainAbility/pages/index/index.js` | Subscription, calibration and tilt-to-color mapping |
| `entry/src/main/js/MainAbility/pages/index/index.hml` | Values and the Reset button; background bound to `bgColor` |
| `entry/src/main/js/MainAbility/pages/index/index.css` | Styles |
| `entry/src/main/config.json` | App and module config: bundle name, device type, page list |

## How the mapping works

1. The first sample after start or Reset is stored in `neutralY`; 0 means "not calibrated yet".
2. `angle` is `(y - neutralY) * 50`, rounded. It is a scaled acceleration difference, not degrees.
3. The value is limited to -45 to 45 for the color and mapped to 0 to 255, so the neutral position gives 128 (mid gray).
4. `bgColor` is set to `rgb(v, v, v)`.

- The subscription starts 300 ms after `onInit`, with interval `ui`.
- To change the sensitivity, change the factor 50: the full range is reached at 0.9 m/s² from neutral.

## Build and run

1. Open the repository root in DevEco Studio 5.1.1 or later (`modelVersion` in `hvigor/hvigor-config.json5`) and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Sensor values need a physical SportWatch: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).

## Conventions

- Lite JS only: no `@kit.*` imports and no ArkUI components. The only import is `@system.sensor`.
- Keep the `unsubscribeAccelerometer` call in `onDestroy`.
- README and project titles use title case for every word: "How To ...", not "How to ...".
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
