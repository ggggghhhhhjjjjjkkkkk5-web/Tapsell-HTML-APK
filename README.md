# ماشین حساب — Android APK project

- Application ID: `com.jskstudio.calculator50`
- Offline-first Android WebView wrapper.
- HTML source: `app/src/main/assets/index.html`
- GitHub Actions builds a debug APK on pushes to `main` and on manual dispatch.
- No converter branding or watermark is included.

## Build APK

Open **Actions → Build Android APK → Run workflow**. Download the `calculator-debug-apk` artifact when the run completes.

## Tapsell integration status

The Android wrapper and internet permission are prepared, but Tapsell ads are NOT active yet. The official SDK version and integration code must be added using the current Tapsell Android documentation. Then the publisher App Key and ad placement/zone ID can be added securely as GitHub Actions secrets; do not publish credentials in source files.
