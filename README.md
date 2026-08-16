# Liminal Suite for Android — Releases

This is the official binary-only release feed for Liminal Suite for Android. Application source remains private in `massdex/liminal-android`; no source or signing material is published here.

Liminal combines four focused display utilities: Veil, Gaze, Ember, and Dusk.

## Two Android identities

Liminal 2 adopts the permanent `io.massdex.liminal` package and a new product-specific signing identity. Android treats that as a separate app, so it installs beside the legacy `app.veil.standby` package.

- **Legacy migration bridge:** [v1.15.18](https://github.com/massdex/liminal-android-releases/releases/tag/v1.15.18), asset family `Liminal-Android-v1…apk`, certificate SHA-256 `918c80a2cc5ed5ab7d4aeffca51d5d28256beecef7dcf73df997f50af47fbf73`.
- **Current manual installation:** [v2.0.1](https://github.com/massdex/liminal-android-releases/releases/tag/v2.0.1), asset family `Liminal-Suite-v2…apk`, package `io.massdex.liminal`, certificate SHA-256 `c393699e139d42891b307cb46e71b72ef532f4a0c53b3a561c8bdfc3490b4d9d`.

GitHub's single `latest` pointer intentionally remains on v1.15.18 so legacy installations are guided to the settings-export bridge rather than offered a different package. Liminal 2 scans the stable release list for the newest v2-family APK and verifies its package, version, digest, and v2 signer.

## Migrate safely

1. Update the legacy app to v1.15.18.
2. Use **Home > Settings transfer > Export settings**.
3. Install v2.0.1 side by side and import that file.
4. Re-enable Android-controlled permissions, Accessibility, battery/launch management, exact alarms, Quick Settings tiles, and widgets.
5. Verify all four utilities before optionally removing the legacy app.

The migration archive carries selected preferences, schedules, appearance choices, and completed local history. It does not transfer active overlays, wake locks, temporary unlocks, updater downloads, or Android permission grants.

## Integrity and privacy

Each v2 release contains the signed APK, a `.sha256` checksum, and a JSON release manifest. Android always requires final user confirmation before installation. This repository never contains app source, private keys, credentials, analytics, or user data.

Historical release notes before retained source history were reconstructed from signed APKs and the development record.