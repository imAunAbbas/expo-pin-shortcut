# expo-pin-shortcut

[![npm](https://img.shields.io/npm/v/expo-pin-shortcut.svg)](https://www.npmjs.com/package/expo-pin-shortcut)
[![Android](https://img.shields.io/badge/Android-✓-green)](#)
[![iOS](https://img.shields.io/badge/iOS-no--op-lightgrey)](#ios)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Pin a shortcut to the Android home screen from your Expo or React Native app — like Chrome's "Add to Home Screen" for websites, but invokable from your own app for arbitrary deep links.

> **Android-only by design.** iOS does not provide a programmatic API for adding home screen icons. On iOS this module's `pin()` throws `E_UNSUPPORTED` and `isSupported()` returns `false`. See [iOS](#ios) below for the rationale.

> **Renamed:** this package was previously published as `@aun-abbas/expo-pin-shortcut`. See [Migrating from `@aun-abbas/expo-pin-shortcut`](#migrating-from-aun-abbasexpo-pin-shortcut).

## Pinned shortcut vs. App shortcut

This package creates **pinned shortcuts** — actual icons placed on the user's home screen, separately from your app icon, with their own labels and (optionally) custom favicons. Tapping one fires a deep link into your app.

It does **not** create *app shortcuts* (the menu that pops up when long-pressing your app icon). For that, use [`expo-quick-actions`](https://github.com/EvanBacon/expo-quick-actions) or [`@rn-bridge/react-native-shortcuts`](https://www.npmjs.com/package/@rn-bridge/react-native-shortcuts) — both of which are about the long-press menu, not the home screen itself.

## Installation

### Expo

```sh
yarn add expo-pin-shortcut
npx expo prebuild --clean
yarn android
```

The module autolinks via Expo's module system. No manual configuration needed.

### Bare React Native (without Expo)

```sh
yarn add expo-pin-shortcut
npx install-expo-modules    # only the first time you add an Expo module
cd android && ./gradlew assembleDebug
```

`npx install-expo-modules` installs `expo` + `expo-modules-core` and wires up the autolinking. Once installed, all Expo modules (including this one) work in a bare RN project.

## Migrating from `@aun-abbas/expo-pin-shortcut`

Version `0.3.0` is the first release under the new name. The JS API (`appShortcut.isSupported()` / `appShortcut.pin()`) is unchanged.

```sh
yarn remove @aun-abbas/expo-pin-shortcut
yarn add expo-pin-shortcut
```

```diff
- import { appShortcut } from '@aun-abbas/expo-pin-shortcut';
+ import { appShortcut } from 'expo-pin-shortcut';
```

Then rebuild the native app (`npx expo prebuild --clean` for Expo, or re-run `pod install` and a Gradle build for bare React Native). A JS reload alone is not enough: the native module is now registered as `ExpoPinShortcut` (was `AppShortcut`) and the iOS pod is now `ExpoPinShortcut`.

Shortcuts users already pinned with `0.2.0` keep working — the shortcut host activity's class name is unchanged.

## Usage

```ts
import { appShortcut } from 'expo-pin-shortcut';

if (appShortcut.isSupported()) {
  try {
    const ok = await appShortcut.pin({
      id: 'unique-shortcut-id',
      label: 'My Shortcut',
      uri: 'myapp://route?param=value',
      iconUrl: 'https://example.com/icon.png',
    });
    if (ok) {
      // Pin request was accepted by the launcher; the user has been prompted.
    }
  } catch (err) {
    // err.code: 'E_UNSUPPORTED' | 'E_INVALID_ARGS' | 'E_INVALID_URI' | 'E_PIN_FAILED'
    console.warn(err);
  }
}
```

For tapping the shortcut to actually open your app, your app must register an intent filter for the URI scheme you used. With Expo Router, this is automatic if `uri` uses your app's `scheme` from `app.json`.

## API

### `appShortcut.isSupported(): boolean`

Synchronous. Returns `true` if the device's default launcher accepts pinned shortcut requests.

- **Android:** wraps `ShortcutManagerCompat.isRequestPinShortcutSupported()`. Most modern launchers (Pixel Launcher, Nova, Samsung One UI) return `true`. Some AOSP emulator launchers return `false`.
- **iOS:** always returns `false`.
- **Web:** always returns `false`.

### `appShortcut.pin(input: PinShortcutInput): Promise<boolean>`

Asks the launcher to pin a shortcut. The launcher typically shows a system dialog asking the user to confirm.

```ts
interface PinShortcutInput {
  /** Stable identifier for the shortcut. Re-using an existing id replaces that pin. */
  id: string;
  /** Label shown under the icon on the home screen. */
  label: string;
  /** Deep link URI opened when the shortcut is tapped, e.g. `myapp://route`. */
  uri: string;
  /** Optional remote favicon URL. Falls back to your app's launcher icon. */
  iconUrl?: string | null;
}
```

**Resolves with `true`** if the launcher accepted the pin request (the user has been shown the confirm dialog). Note: the resolved `true` does **not** guarantee the user actually accepted — Android does not surface that signal back to your app reliably. It only confirms the request was delivered.

**Resolves with `false`** on iOS / web (no-op).

**Throws `CodedException`** on Android with one of:
- `E_UNSUPPORTED` — launcher does not support pinning. Falls back gracefully; show a toast.
- `E_INVALID_ARGS` — `id`, `label`, or `uri` was empty.
- `E_INVALID_URI` — `uri` could not be parsed.
- `E_PIN_FAILED` — anything else went wrong (icon download crash, system error). The exception message includes the underlying class + message.

## Surviving launcher-icon swaps

Apps that swap their launcher icon at runtime (e.g. via `expo-alternate-app-icons`) typically do so by enabling an `<activity-alias>` and disabling the original `MainActivity`. By default, Android removes pinned shortcuts whose owning activity has been disabled, so every shortcut your users pinned would vanish on the next icon switch.

Since `0.2.0`, this module bundles a tiny always-enabled `ShortcutHostActivity` and anchors every pinned shortcut to it via `ShortcutInfo.setActivity(...)`. The host is never launched (its `onCreate` calls `finish()` immediately) — it exists only as stable metadata. Pinned shortcuts now survive arbitrary icon swaps.

> Existing shortcuts pinned with `0.1.0` were anchored to `MainActivity` and cannot be retroactively re-anchored — Android pins are immutable in that respect. Users who already had pinned shortcuts will need to re-pin them once after upgrading.

For the click intent itself to survive the swap, your launcher activity's deep-link `<intent-filter>` must also be present on each `<activity-alias>` (otherwise `ACTION_VIEW` can't resolve while an alternate icon is active). The host activity solves the *ownership* half of the problem; the intent-filter mirroring is your app's responsibility.

## Icon handling

If you pass `iconUrl`, the native side downloads the bitmap on a background thread, then renders it onto a 432×432 white square with ~20% padding to survive launcher icon masking (adaptive icon shape). If the download fails or `iconUrl` is null, the launcher icon (`R.mipmap.ic_launcher`) is used instead.

## iOS

iOS does not expose a programmatic API for adding home screen icons. This is an explicit Apple platform decision, not an oversight, and has not changed through iOS 26.

The closest analogues — `UIApplicationShortcutItem` (long-press app menu), Shortcuts.app workflows, Universal Links + Safari "Add to Home Screen" — are all the wrong shape for this feature. Rather than ship a half-implementation that confuses users, this module is explicitly Android-only on iOS.

If your use case can be served by long-press app shortcuts, see [`expo-quick-actions`](https://github.com/EvanBacon/expo-quick-actions).

## Why this exists

I wanted Chrome's "Add to Home Screen" experience for arbitrary deep links inside my own app. None of the existing `react-native-*-shortcuts` packages on npm wrap `requestPinShortcut` — they all do app shortcuts (the long-press menu). So I built this.

## License

[MIT](LICENSE) © Aun Abbas
