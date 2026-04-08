# Psychiatric Dosing Guide (v2.0)

Offline reference for dosing of second-generation antipsychotics (risperidone, paliperidone, aripiprazole) in oral and long-acting injectable (LAI) forms. Single-file HTML app + Android WebView wrapper.

## Downloads

- **Android APK** (debug, ~3 MB): see [releases/v2.0/](releases/v2.0/) or the GitHub Release.
- **Web version**: https://zazzool.github.io/psychiatric-dosing-guide/ (GitHub Pages)

## Features v2.0

- Sticky sidebar navigation (desktop) / burger drawer (mobile), with IntersectionObserver-driven active-section highlighting.
- Full-text fuzzy search (Fuse.js 7.0.0) with `<mark>` highlighting; threshold 0.35, min 2 chars.
- Offline-first: single-file HTML, no network requests. Android APK loads `file:///android_asset/index.html` in a WebView.
- Automatic dark/light theme (follows system `prefers-color-scheme`).

## Android package

- applicationId: `ru.mosdoctor.psychdosing`
- versionCode: 2, versionName: `2.0`
- minSdk 24, targetSdk 34
- WebView: JavaScript + DOM storage enabled, zoom controls enabled.

## Build from source

```
cd android
gradle assembleDebug
```
Requires JDK 17, Android SDK 34, build-tools 34.0.0, Gradle 8.5.

Result: `android/app/build/outputs/apk/debug/app-debug.apk`

## Disclaimer

**Not for self-prescription.** This is a professional reference tool intended for licensed psychiatrists and allied specialists. All dosing decisions must be made by a qualified clinician based on the individual patient, current official prescribing information (SmPC / instructions), national guidelines, and clinical judgment. The authors disclaim all liability for any use or misuse of this content. Use at your own risk.

## License

MIT — see [LICENSE](LICENSE).
