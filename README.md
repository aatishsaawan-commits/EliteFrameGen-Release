# EliteFrameGen v0.6.0-beta1

EliteFrameGen (EFG) is a standalone Android frame interpolation app. It captures an app or display, estimates movement between consecutive frames on the GPU, and shows generated in-between frames in an overlay.

No PC and no external DLL files are needed. The whole pacing engine runs on the device.

## Download

Official signed APK releases are on the [Releases page](https://github.com/aatishsaawan-commits/EliteFrameGen-Release/releases/latest). Download the latest `EliteFrameGen-*-release.apk` file and install it on your Android 10–17 device.

Report bugs on the [Issues page](https://github.com/aatishsaawan-commits/EliteFrameGen-Release/issues/new?template=bug_report.md).


## Features

- 100% standalone native Android frame interpolation (OpenGL ES 3.0 + C++ NDK pacing engine).
- Android 10–17 support (API 29–37).
- 1:1 TextureView touch-passthrough overlay.
- Optional Trusted Accessibility Overlay for devices that block regular overlay touches.
- Root Capture (Magisk, KernelSU, KernelSU Next, APatch).
- Low-Latency (Reflex-style) Mode.
- Self-Healing Telemetry Watchdog.

## How to Use

1. Choose **Android screen capture**.
2. Start with **Standard touch pass-through**. If game taps still do not reach the game, turn on **Trusted overlay (Accessibility)** and enable EliteFrameGen in Accessibility settings.
3. Start at 50% scale and x2 on an older phone.
4. Tap **Start frame generation** and approve any overlay, notification, accessibility, and screen-capture prompts for the mode you chose.
5. On Android 14+, select **A single app**, then choose the game.
6. Stop from EliteFrameGen or the ongoing notification.

## Installation Guide (Android 10–17 & One UI)

Because EliteFrameGen targets Android 17 (API 37) and uses an optional Accessibility overlay, Google Play Protect or stock OEM installers (including ZArchiver, which uses the default system installer) may block installation on some devices.

If installation is blocked or "App not installed" appears, tap **More details → Install anyway**, or install the APK using **MT Manager** (official download: https://mt-manager.en.uptodown.com/android).

## Capture sources

### Android screen capture (recommended)

Uses Android's MediaProjection consent prompt. On Android 14+, choose **A single app** and select the game. Android 10–13 may only offer full-display capture, which can include the overlay and create a repeating image. Secure layers and content protected by Android remain unavailable.

### Root capture (experimental)

Requires Android 12+, a rooted device, root-manager approval, and a compatible hidden capture API on that phone. It selects an app and requests UID-filtered capture; if that option is missing, it stops instead of falling back to full-display capture. Root capture does not bypass `FLAG_SECURE`.

Root mode is not confirmed to work across Android builds. Root access may itself be detected by online games. Avoid using root capture with competitive online games.

## Touch and online-game compatibility

EliteFrameGen does not inject code into games, hook their Vulkan/OpenGL rendering, simulate input, or bypass anti-cheat. The normal capture path uses Android's screen-capture APIs and a display overlay.

Android 12 and newer can block touches passing through a regular app overlay. **Standard touch pass-through** lowers the window opacity to Android's reported limit (normally 0.8), which can make the output look slightly transparent. Some device builds may still block taps.

If that does not work, enable **Trusted overlay (Accessibility)**. Android treats this window type as trusted for touch pass-through. The service can open Notifications or Quick Settings only when you tap the matching HUD shortcut; it does not read screen or notification content, inspect accessibility events, perform gestures, or automate taps. Android will show an Accessibility warning because this is a powerful system setting. Enable the service only if you understand and want this behavior.

For sideloaded APKs on some Android 13+ devices, Android may require **Allow restricted settings** on EliteFrameGen's App info page before its service can be enabled.

Each publisher decides which capture and overlay tools are allowed. There is no technical way for EliteFrameGen to guarantee that every online game will permit overlays or that an account cannot be penalized. Check the game's rules before using it.

## Permissions and access

The app uses:

- **Display over other apps** to present generated frames.
- **Screen capture approval** for the recommended MediaProjection mode.
- **Notifications** for the ongoing session and Stop action.
- **Accessibility service** only if you turn on trusted touch pass-through. It does not retrieve app window content or simulate input.
- **Root approval** only if you choose the experimental root source.

The app does not request camera, microphone, storage, or network access. The update and feedback buttons open GitHub in the browser; the app itself does not fetch updates.

## Beta Testing & Bug Report Guide

Help improve EliteFrameGen by reporting bugs. When you file a report, include:

- Device Model
- GPU
- Android Version
- Diagnostic Log export (use "Export / Share Diagnostic Log" in the app)

## Free & Community-Supported

EliteFrameGen is free and community-supported. There is no paid tier and no ads. Contributions, testing, and feedback are welcome.

## Source and licensing

This repository includes portions of the earlier OpenFrameGen v3 project; those portions remain under MIT, with the original license text preserved at [licenses/OpenFrameGen-MIT.txt](licenses/OpenFrameGen-MIT.txt). New EliteFrameGen-specific contributions are reserved unless a separate license says otherwise. Third-party dependencies keep their own terms; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). See [LICENSE](LICENSE).