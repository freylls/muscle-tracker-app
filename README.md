# MuscleGotchi — Pixel-Art Workout Tracker

## Features
- **Interactive Body Map**: Tap any muscle group on the front/back diagram. Markers shift from **gray** (untracked) to **green → yellow → red** based on recovery and detraining timelines, with a flashing **⚠️** badge when within 3 days of losing strength/size.
- **Animated Pixel-Art Sprites**: Each muscle has a custom 32×32 animated mascot whose expression reacts to your training status. Tap the sprite to view **Current Stats** or **Add Workout**.
- **Complete Strength & Recovery Tracking**: Tracks optimal training frequency, days since last workout, days until shrinking, auto-adjusted rest timer, actual/estimated 1RM, and recommended working weight (70% 1RM scaled to age, sex, height, and body weight).
- **Global Workout Calendar & Volume Chart**: Inspect daily workout logs on an interactive monthly calendar and compare weekly/monthly sets and tonnage across all 15 muscle groups.

## How to Compile APK on GitHub
1. Create a new GitHub repository and upload:
   - `index.html`
   - `package.json`
   - `capacitor.config.json`
   - `README.md`
   - Place `build-android.yml` inside `.github/workflows/build-android.yml`
   - Save your muscle diagram image in the root folder as `muscle-diagram.png`
2. Open the **Actions** tab in your GitHub repository and download **MuscleGotchi-Debug-APK** once the build completes.
