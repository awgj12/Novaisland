# Nova Island

A fluid, interactive island for Android 8.0+, drawn around your front camera.

## Features
- Interruptible spring physics that behaves the same at 60, 90 and 120 Hz
- Liquid split: a second live activity buds off into its own bubble
- Media: artwork, artwork-tinted waveform (decorative), seek, previous / play / next
- Calls and timers from any app whose ongoing notification supports them
- Notification pop-ups that respect Do Not Disturb and silent channels
- Charging and sound-mode indicators, haptics, adjustable fit and bounce
- No internet permission, no third-party runtime libraries

## Gestures
| Gesture | Action |
|---|---|
| Tap / swipe down | Expand |
| Tap expanded / long-press expanded | Open the app |
| Tap bubble | Open that app |
| Swipe left / right on media | Next / previous track |
| Swipe up | Collapse or dismiss pop-up |
| Tap outside | Collapse |

## Get the APK
1. Push this folder to a GitHub repository.
2. Open **Actions → Build APK** and wait for the green check.
3. Download the **nova-island-apk** artifact, unzip it and install `app-debug.apk`.

## Setup on the phone
1. Open Nova Island and enable it under Accessibility.
2. Grant notification access.
3. If either is greyed out (Android 13+, sideloaded apps): open the app info page,
   use the ⋮ menu → **Allow restricted settings**, then try again.
   Menu names vary between phone brands.
4. Use the sliders to line the island up with your camera.

## Notes
- This is a debug build. Each CI run may sign with a different key, so uninstall
  the old version before installing a new one. Use your own release key to fix this.
- Some phone brands stop background services; exclude the app from battery
  optimisation if the island disappears.
- The island hides in landscape and, by default, on the lock screen.
- Google Play restricts accessibility service use; review its policy before publishing.
- Independent project, not affiliated with or endorsed by Apple.
