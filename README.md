# OPSIE Android Releases

Private distribution repository for **OPSIE** Android APK releases.

OPSIE (Out-of-sample Performance & Score Intelligence Ephemeris) is a private, read-only status monitor for **Numerai**, **CrowdCent**, and **Yiedl** submissions. It tracks submission windows, scores, payouts, and stake across your profiles. API keys are stored in an encrypted local Stronghold vault and never shared.

## Current release

**v0.2.0** — `OPSIE-v0.2.0-arm64.apk` (beta build, arm64-v8a)

- Signed with the local Android debug key for device testing.
- Hardened build: no embedded secrets, no local-path leaks, no stale branding.
- Features: submission window tracking, CrowdCent challenge monitor, Yiedl submission tracking, QR credential scanning, feedback panel with diagnostics.
- SHA-256: `c448a9935f6e334ba1c7d1a69dcff5b20ca5837d9513e1d9a26a696254b987f5`

## Download

- **GitHub Releases**: https://github.com/Haystakw/opsie/releases
- **Website**: https://www.opsie.cfd/ → download APK or scan the QR code

## Requirements

- Android 7.0+ (API 24), arm64-v8a architecture.
- Not a production-signed or Play Store release.

## Previous releases

- **v0.1.0** — `OPSIE-v0.1.0-arm64.apk` (alpha build, arm64-v8a). Initial release.

## Privacy

OPSIE stores all credentials in a local encrypted Stronghold vault. No data is sent to any third-party server. The app is read-only — it never uploads predictions or modifies account settings.
