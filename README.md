# NeonPlayer for iOS

A native SwiftUI adaptation inspired by the [main NeonPlayer Linux project](https://github.com/kcijseries/NeonPlayer). The iOS app follows the Android version's dark neon look and uses its launcher icon.

## Features

- Import individual audio files or scan selected folders from the iOS Files app
- Browse tracks by album, artist, genre, or imported folder; search; view favorites and recent imports
- Create playlists and add tracks from the library
- Playback controls with shuffle, repeat, seeking, and background audio
- iOS AVFoundation audio playback

Some audio formats supported by Android or Linux may not play on iOS. Lyrics, replay gain, crossfade, equalizer controls, embedded cover art, and desktop media-key integration are not ported yet.

## Sideload the unsigned IPA

Open the [GitHub Actions builds](https://github.com/kcijseries/NeonPlayer-iOS/actions/workflows/build-unsigned-ipa.yml) and choose the newest successful run. Download its **NeonPlayer-unsigned-IPA** artifact ZIP and extract **NeonPlayer-unsigned.ipa**. Install the IPA with a sideloading tool; that tool must sign it for your device. GitHub retains each artifact for 7 days.

## Build details

- Version **2.1.1**, bundle identifier **com.neonplayer.ios**
- Minimum iOS version: **17**
- The source archive includes the Xcode project and a local build recipe.
- Workflow: .github/workflows/build-unsigned-ipa.yml
