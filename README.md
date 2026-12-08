# Hogwarts Legacy on iPhone — Build Notes

An unofficial guide to the locally built iOS configuration for **Hogwarts Legacy, Nintendo Switch version 1.0.5**. This page documents the options visible in the latest local IPA build. It is not an official Hogwarts Legacy, Warner Bros. Games, Nintendo, or NXNative release.

> **The IPA and game files are not distributed in this repository.** The app package contains game-derived executable and graphics data. Use the upstream build project with a copy and keys you dumped from your own Switch. Never upload or send game dumps, keys, saves, or extracted game files.

## App options

The latest local IPA exposes these settings:

| Section | Options |
| --- | --- |
| Game | Play screen, Docked or Handheld mode, game language, frame-rate counter |
| Graphics | Fit or Stretch screen, Native / 85% / 75% output resolution, game-default / 4× / 8× texture filtering, Standard or MetalFX upscaling |
| Controls | Touch feedback, game rumble, rumble strength and cutoff |
| Performance | 30 FPS or 60 FPS target, frame buffering, Metal 4 pipelines, pipeline prebuild, encode thread, performance HUD |
| Optional cheat | Player invulnerability toggle |

The FPS choice is a target. Actual frame rate depends on the scene, thermal state, iPhone model, and settings. MetalFX, higher output resolution, filtering, frame buffering, and Metal 4 pipelines can affect image quality, latency, memory use, or performance. Pipeline prebuild can make the first launch wait several minutes.

## Device and game requirements

- This IPA declares **iOS 26.0** as its minimum operating system.
- The local build was generated for Hogwarts Legacy Switch update **1.0.5**.
- Building requires your own legally acquired Switch base game and update files, plus the `prod.keys` file dumped from your own Switch.
- The build process and supported-device requirements are maintained by the upstream [NXNative project](https://github.com/seedds/nxnative). Follow its current build instructions and known-issues notes; this repository does not include NXNative's source tree.
- The resulting IPA is unsigned and must be signed and installed with a compatible sideloading tool.

## Build and install

1. Read the current [NXNative README](https://github.com/seedds/nxnative#readme) and verify its supported hardware and software before building.
2. Keep your own base game, update, and `prod.keys` in a local folder outside this repository.
3. Follow the upstream build guide to generate an IPA on your own computer.
4. Sign and sideload the IPA to your own iPhone. The build notes here do not provide game files, keys, an IPA, or a download for either.
5. Use the app's Play screen to select graphics, controls, and performance settings before launching.

## Known limits

- A 60 FPS target does not guarantee 60 FPS, and a 30 FPS target does not remove all slowdowns.
- Graphics can vary by scene and shader cache. The terrain-repair build has not been independently re-tested against every location or effect, so black or missing terrain and other shader artifacts may remain.
- The first launch may take longer while the app prepares graphics pipelines.
- This guide records the options found in the local IPA metadata. It does not claim complete gameplay, stability, or graphics verification on every iPhone.

## Updates and support

For project updates and general setup support, visit [Telegram: @iloadersupport](https://t.me/iloadersupport). The channel is not a source for game data; please do not send or request game dumps, product keys, or copyrighted game files there.

## Credits

The iOS build is based on the open-source [NXNative project](https://github.com/seedds/nxnative) and its third-party components. See the upstream repository for source code, licenses, acknowledgements, and current development details. Hogwarts Legacy and related names are trademarks of their respective owners. This community guide is unaffiliated with them.
