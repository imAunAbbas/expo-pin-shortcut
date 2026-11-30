# Changelog

All notable changes to this project are documented here. This project follows [Semantic Versioning](https://semver.org/) (in `0.x`, a minor bump may contain breaking changes).

## 0.3.0 — 2026-11-30

### Breaking

- **Renamed the npm package** from `@aun-abbas/expo-pin-shortcut` to `expo-pin-shortcut`. Update your dependency and imports; see the README's migration section.
- **Renamed the native module** from `AppShortcut` to `ExpoPinShortcut` (Android and iOS), and the iOS pod from `AppShortcut` to `ExpoPinShortcut`, to avoid clashing with other modules. The JS API is unchanged, but a native rebuild is required.

### Changed

- `android/build.gradle`: replaced the deprecated `lintOptions` block with `lint`, and aligned the library version with the package version.

### Notes

- The Kotlin package (`expo.modules.appshortcut`) and the `ShortcutHostActivity` class name are intentionally unchanged, so shortcuts pinned with `0.2.0` keep their anchor.

## 0.2.0 — 2026-05-04

### Fixed

- Pinned shortcuts now survive launcher-icon swaps (e.g. via `expo-alternate-app-icons`). Every shortcut is anchored to a bundled, always-enabled `ShortcutHostActivity` instead of `MainActivity`. Shortcuts pinned with `0.1.0` must be re-pinned once.

## 0.1.0 — 2026-04-28

- Initial release: `appShortcut.isSupported()` and `appShortcut.pin()` for Android pinned shortcuts, with optional remote favicon icons. iOS is a no-op.
