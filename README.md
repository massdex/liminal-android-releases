# Liminal Suite for Android — Releases

This is the official binary-only release feed for Liminal Suite for Android. Application source remains private in `massdex/liminal-android`; no source or signing material is published here.

Liminal combines four focused display utilities: Veil, Gaze, Ember, and Dusk.

## Current Android identity

Liminal 2 uses the permanent `io.massdex.liminal` package and its product-specific signing identity.

- **Current release:** [v2.0.3](https://github.com/massdex/liminal-android-releases/releases/tag/v2.0.3), asset family `Liminal-Suite-v2…apk`, package `io.massdex.liminal`, certificate SHA-256 `c393699e139d42891b307cb46e71b72ef532f4a0c53b3a561c8bdfc3490b4d9d`.
- **Historical transition bridge:** [v1.15.18](https://github.com/massdex/liminal-android-releases/releases/tag/v1.15.18), legacy package `app.veil.standby`, certificate SHA-256 `918c80a2cc5ed5ab7d4aeffca51d5d28256beecef7dcf73df997f50af47fbf73`.

GitHub's `latest` pointer follows the current Liminal 2 release. Liminal 2 also scans the stable release list for the newest v2-family APK and verifies its canonical repository path, package, version, digest, and v2 signer before Android is asked to install it.

## Install and update

Install the current v2 APK manually once, or use the in-app updater from an existing Liminal 2 installation. Android always requires final installation confirmation.

The one-time transition from the historical package is complete, and the temporary Settings Transfer interface no longer ships in the current app. Historical v1.15.18, v2.0.0, and v2.0.1 releases remain intact for provenance and recovery.

## Integrity and privacy

Each v2 release includes a signed APK, a `.sha256` checksum, and a JSON release manifest. Starting with v2.0.3, [the release index](RELEASES.json) also identifies the versioned copies in this repository. Earlier versions remain available through their original GitHub releases.

Historical release notes before retained source history were reconstructed from signed APKs and the development record.
