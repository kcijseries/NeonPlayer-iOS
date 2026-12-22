# NeonPlayer for iOS

NeonPlayer for iOS is a native SwiftUI port inspired by the [main NeonPlayer Linux project](https://github.com/kcijseries/NeonPlayer). The original repository contains the desktop app, releases, and Linux-specific documentation; this repository contains the separate iOS adaptation.

## Features

- Import audio files from the iOS Files app into a local library
- Browse tracks by album, artist, and genre; search the library; view favorites and recent imports
- Playback controls with shuffle, repeat, seeking, and background audio
- NeonPlayer-inspired dark neon styling

Audio decoding follows iOS AVFoundation support, so some formats supported by the Linux desktop app may not play on iOS. Desktop features such as folder scanning, lyrics, replay gain, crossfade, and desktop media-key integration are not part of this iOS port yet.

## Sideload the unsigned IPA

1. Open the [GitHub Actions build run](https://github.com/kcijseries/NeonPlayer-iOS/actions/runs/51105272839).
2. Download the **NeonPlayer-unsigned-IPA** artifact ZIP and extract **NeonPlayer-unsigned.ipa**.
3. Install it with your sideloading tool. The IPA is unsigned; the sideloading tool must sign it for your device.

The artifact is retained by GitHub for 7 days. Run the workflow again from **Actions → Build unsigned iOS IPA → Run workflow** to create a fresh artifact.

## Build details

- Native SwiftUI app, bundle identifier **com.neonplayer.ios**
- Minimum deployment target: iOS 17
- Manual unsigned build workflow: **.github/workflows/build-unsigned-ipa.yml**
- The source archive includes a README with local Xcode build commands.
