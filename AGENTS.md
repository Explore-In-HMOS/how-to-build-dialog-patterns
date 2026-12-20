# How to Build Dialog Patterns for HarmonyOS Wearables

HarmonyOS smart watch codelab that shows six ArkUI dialog patterns on a round screen, each tied to a watch scenario. A scrolling launcher list opens: an alarm confirmation (`@CustomDialog` with Stop/Snooze), a workout pause menu (`CustomContentDialogV2` opened with `openCustomDialog`), a settings panel (`bindSheet`), notification actions (`UIContext.showActionSheet` with Reply/Mute/Delete), a timer alert (`AlertDialogV2`) and a quick reply popover (`PopoverDialogV2`). A status line at the top shows the last action taken. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one `@Entry` page (V1 state: `@State`) |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | ArkUI (`AlertDialogV2`, `CustomContentDialogV2`, `PopoverDialogV2`, `AdvancedDialogV2Button`, `LengthMetrics`, `PromptAction`), Ability Kit, Core File Kit (backup template) |
| Permissions | None |
| Third-party packages | None |
| Tested on | Huawei Watch 5 (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `AlarmConfirmationDialog` (`@CustomDialog`) and the `Index` page with every launcher, dialog builder and status handler |
| `entry/src/main/resources/base/element/string.json` | All visible texts (titles, actions, status messages) |
| `entry/src/main/resources/base/element/color.json` | Dialog and accent colors (`dialog_background`, `accent_orange`, `accent_cyan` ...) |
| `entry/src/test/`, `entry/src/ohosTest/` | Template tests only |

## How the dialogs are opened

| Pattern | Mechanism | Closing |
|---|---|---|
| Alarm | `CustomDialogController` with `AlarmConfirmationDialog` | Controller, `onStop`/`onSnooze` callbacks |
| Workout pause | `getPromptAction().openCustomDialog({ builder })` with `CustomContentDialogV2` | `closeCustomDialog(dialogV2Id)`; the id is stored from the open promise |
| Timer alert | Same `openCustomDialog` path with `AlertDialogV2` | Same stored id |
| Settings | `.bindSheet(isSettingsSheetVisible, settingsSheetContent)` on the page `Scroll` | Set the flag to false |
| Notification actions | `getUIContext().showActionSheet` | Built-in; `cancel` sets a status |
| Quick reply | `PopoverDialogV2` bound to a target button through `isQuickReplyPopoverVisible` | Set the flag to false |

- Only one DialogV2 id is kept (`dialogV2Id`, `-1` when closed); opening a second DialogV2 before closing the first would lose the first id.
- Every visible string is a `$r('app.string.*')` resource; add new texts to `string.json`, not inline.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later (hvigor `modelVersion` 6.0.1).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2026 Explore-In-HMOS`.
