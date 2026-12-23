# NeonPlayer for iOS

A native SwiftUI adaptation inspired by the [main NeonPlayer Linux project](https://github.com/kcijseries/NeonPlayer). The iOS app follows the Android version's dark neon look and uses its launcher icon.

## Latest build

Version **2.1.2** built successfully in [GitHub Actions run #5](https://github.com/kcijseries/NeonPlayer-iOS/actions/runs/51195483382) from commit [da7bece](https://github.com/kcijseries/NeonPlayer-iOS/commit/da7beceb4b414e5775b9c9fd93f100b8db686d50). Open the run and download **NeonPlayer-unsigned-IPA** from its **Artifacts** section. Extract **NeonPlayer-unsigned.ipa** from the artifact ZIP.

GitHub requires a sign-in to download workflow artifacts, and retains this artifact for 7 days. For a permanent public IPA, upload it as a GitHub Release asset.

## Screenshots

<img width="585" height="1266" alt="IMG_0013" src="https://github.com/user-attachments/assets/760c115f-9d61-4428-8919-93902a2bb6a0" />
<img width="585" height="1266" alt="IMG_0012" src="https://github.com/user-attachments/assets/6d94ec4a-938b-483e-bfac-fbd54c6d9258" />
<img width="585" height="1266" alt="IMG_0011" src="https://github.com/user-attachments/assets/98af81a0-ccfb-4383-ac8e-94081dc88d60" />


## Features

- Import individual audio files or scan selected folders from the iOS Files app
- Browse tracks by album, artist, genre, or imported folder; selecting an artist opens albums, and selecting an album opens its tracks
- Search the library; view favorites and recently imported tracks
- Create playlists and add tracks from the library
- Playback queue, previous/next, shuffle, repeat off/all/one, seeking, and playback speed
- Continue audio in the background with iOS lock-screen and headset media controls
- iOS AVFoundation audio playback

## Android feature gaps

The iOS app is not yet functionally identical to the Android app. It does not currently include synchronized lyrics, audio equalizer, replay-gain normalization, crossfade, sleep timer, Android home-screen widgets, or Android-style embedded artwork presentation. iOS also relies on the Files picker and AVFoundation, so supported formats can differ from Android.

## Sideload the unsigned IPA

Install the extracted IPA with a sideloading tool; the tool must sign it for your device.

## Build details

- Version **2.1.2**, bundle identifier **com.neonplayer.ios**
- Minimum iOS version: **17**
- [Source archive](https://github.com/kcijseries/NeonPlayer-iOS/blob/main/NeonPlayer-iOS-source.zip) includes the Xcode project and local build workflow
- Workflow file: .github/workflows/build-unsigned-ipa.yml
