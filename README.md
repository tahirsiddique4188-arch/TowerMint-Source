# TowerMint

Multi-floor AI 2D blueprint to interactive 3D building website studio. Powered by Google Gemini Vision API and Three.js WebGL.

- **Package Name:** `com.TowerMint.tahir`
- **Minimum SDK:** `24` (Android 7.0+)
- **Compile / Target SDK:** `34`

## Key Features

- Multi-floor architecture (1 to 10 floors) with active floor lift selector (`F1`-`F10`) and full tower exterior view.
- 4-layer validation engine: grid snapping, exact room count & overlap check, door clearance zone, and ground-locked (`Y = floorY`) furniture placement.
- Upload any 2D floor plan image and generate structured 3D layouts using your own Gemini API key (stored locally in Settings, never hardcoded).
- Instant demo presets: **Skyline 10F** (10-story tower), **Modern Villa** (2 floors), **Studio Loft** (1 floor).
- Orbit, First-Person Walk (touch joystick + WASD), and Cutaway modes.
- One-click standalone HTML client website export (API key excluded).

## Build APK via GitHub Actions

1. Extract this ZIP so `.github/`, `app/`, `build.gradle.kts`, and `settings.gradle.kts` are directly in the repository root.
2. Push to `main` or `master` branch on GitHub.
3. Open the **Actions** tab, select **Build TowerMint Debug APK**, and download the `TowerMint-debug` APK artifact.
