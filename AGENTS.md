# How to Properly Initialize and Configure Map Kit

HarmonyOS smart watch codelab for Map Kit setup: one full-screen `MapComponent` centered on Beijing (zoom 10, auto day/night, scale and compass controls on, zoom controls off), a loading overlay until the `mapCallback` returns the `MapComponentController`, buildings enabled on the controller, an error overlay with a Retry button when initialization fails, and `show()`/`hide()` on the controller for page visibility. The code is split into model, service and view model (MVVM). Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`); hvigor model 6.0.1 |
| Kits | Map Kit (`@kit.MapKit` `MapComponent`, `map`, `mapCommon`), Basic Services Kit (`AsyncCallback`) |
| Permissions | None |
| Tests | Template Hypium tests only (`entry/src/ohosTest`, `entry/src/test`) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Page loaded by `EntryAbility`; embeds `MapPage` |
| `entry/src/main/ets/pages/MapPage.ets` | `MapComponent` plus initializing and error overlays; calls the view model from `onPageShow`/`onPageHide` |
| `entry/src/main/ets/viewmodel/MapViewModel.ets` | `@Observed` state (`status`, `errorMessage`), map callback, controller `show`/`hide`, `reset` for retry |
| `entry/src/main/ets/service/MapService.ets` | `buildMapOptions()` (camera and controls) and `configureMap()` (buildings) |
| `entry/src/main/ets/model/MapState.ets` | `MapStatus`: `INITIALIZING`, `READY`, `ERROR` |

## Before it runs

- Map Kit needs an AppGallery Connect project with Map Kit enabled for the app's bundle name (`com.hmosdemos.wearable.how_to_properly_initialize_and_configure_map_kit` in `AppScope/app.json5`, or your own).
- Register the SHA-256 fingerprint of your signing certificate in AppGallery Connect; the map stays blank or the callback fails with an auth error otherwise. An automatically generated debug signature works only if its fingerprint is registered.
- The watch needs network access to load map tiles.

## Lifecycle notes

- `MapPage` is marked `@Entry` but is used as a child of `Index`, so its `onPageShow`/`onPageHide` are not called by the framework. Move those hooks to `Index` (or call the view model from there) if you rely on `show()`/`hide()`.
- Retry resets the status to `INITIALIZING`, which rebuilds `MapComponent` with a fresh callback.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use a profile whose certificate fingerprint is registered for Map Kit (see above).
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`) or `agconnect-services.json` credentials.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
