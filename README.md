# Lens Float (Android)

A floating button on top of every app. Tap it, drag over any part of the screen, and Gemini names what's in
that area, shown as a small popup (name + details) with **Copy** and **Lens** (opens the same image in Google
Lens) buttons. Everything is configurable in the app: API key, model, **prompt**, result style, box size, etc.

> **Status:** written without access to an Android SDK, so it has NOT been compiled or run yet. Expect
> to fix a small compile error or two on the first build. Paste the build log back and they're quick to fix.

## Get the APK (pick one)

### A) No Android Studio: build in the cloud with GitHub (free)
1. Create a GitHub account and a new empty repository.
2. Upload everything in this folder (keep the `.github` folder) and commit to `main`.
3. Open the **Actions** tab > **Build APK** > wait ~3-5 min > open the run > download artifact **LensFloat-apk**.
4. Unzip, copy `app-debug.apk` to your phone, tap it, allow "Install unknown apps".

### B) Android Studio
1. Install Android Studio, **File > Open** this folder, let Gradle sync (JDK 17).
2. **Build > Build Bundle(s) / APK(s) > Build APK(s)** -> `app/build/outputs/apk/debug/app-debug.apk`.
   Or plug in your phone with USB debugging and press Run.

## Set up on the phone (Android 11 or newer)
1. Open **Lens Float**. Get a free key at https://aistudio.google.com (Get API key > Create API key), paste it
   in section 2, tap **Test API connection**.
2. Tap **Open Accessibility settings**, find **Lens Float**, turn it ON.
   - Android 13+ may say **Restricted setting** for sideloaded apps: tap **Allow restricted settings (App info)**,
     open the three-dot menu > **Allow restricted settings**, then enable the service again.
3. A blue button appears. Drag to move it. Tap it, drag over the target, release.

## Why an accessibility service?
Android has no public "Google Lens API" and normal apps can't screenshot other apps on demand. The accessibility
service provides an on-demand screenshot (`takeScreenshot`, Android 11+) and lets the app draw the button and popup
without extra permissions. Nothing is captured until you tap the button, and nothing leaves the phone except the
selected crop, sent to the Gemini API.

## Settings
| Setting | Meaning |
|---|---|
| Result | AI popup (name + details) / AI name only / Google Lens only (skips AI, opens Lens) |
| Selection style | Drag a region, or touch to place a fixed-size box (width/height in px) |
| Prompt | Replaces the default instruction. The JSON reply format is enforced separately |
| Model ID | Default `gemini-3.5-flash-lite` (fast); try `gemini-3.6-flash` for more accuracy |
| JPEG quality / max side | Smaller uploads = faster answers |
| Popup seconds, auto-copy, button size/opacity | Self-explanatory |

## Limits
- Apps that block screenshots (banking, DRM video) produce a black image.
- Android allows about one screenshot per second.
- "Lens" depends on the Google app being installed; otherwise a share sheet appears.
- The model is told not to identify real people from faces.
- Free Gemini tier: rate-limited, and Google may use free-tier content to improve its products.

## Layout
`app/src/main/java/com/lensfloat/app/`: `ShotService.kt` (button, screenshot, popup, Lens) | `SelectionView.kt` |
`Gemini.kt` (REST client) | `Cfg.kt` (settings) | `MainActivity.kt` (settings UI + setup guide)
