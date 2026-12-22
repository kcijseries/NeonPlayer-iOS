# NeonPlayer for iOS

A native SwiftUI adaptation inspired by the [main NeonPlayer Linux project](https://github.com/kcijseries/NeonPlayer). The iOS app follows the Android version's dark neon look and uses its launcher icon.

## Latest build

Version **2.1.1** built successfully in [GitHub Actions run #4](https://github.com/kcijseries/NeonPlayer-iOS/actions/runs/51121905092) from commit [f28ad56](https://github.com/kcijseries/NeonPlayer-iOS/commit/f28ad5617384e1728466c6e987906d50956a94cf). Open the run and download **NeonPlayer-unsigned-IPA** from its **Artifacts** section. Extract **NeonPlayer-unsigned.ipa** from the artifact ZIP.

This repository is private. Sign in to a GitHub account with repository access to open the run and download its artifact; otherwise GitHub may show a 404. GitHub retains workflow artifacts for 7 days.

## Features

- Import individual audio files or scan selected folders from the iOS Files app
- Browse tracks by album, artist, genre, or imported folder; search; view favorites and recent imports
- Create playlists and add tracks from the library
- Playback controls with shuffle, repeat, seeking, and background audio
- iOS AVFoundation audio playback

Some audio formats supported by Android or Linux may not play on iOS. Lyrics, replay gain, crossfade, equalizer controls, embedded cover art, and desktop media-key integration are not ported yet.

## Sideload the unsigned IPA

Install the extracted IPA with a sideloading tool; the tool must sign it for your device.

## Build details

- Version **2.1.1**, bundle identifier **com.neonplayer.ios**
- Minimum iOS version: **17**
- [Source archive](https://github.com/kcijseries/NeonPlayer-iOS/blob/main/NeonPlayer-iOS-source.zip) includes the Xcode project and local build workflow
- Workflow file: .github/workflows/build-unsigned-ipa.yml
