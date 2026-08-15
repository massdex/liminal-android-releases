# Liminal Suite for Android — Releases

This is the official binary-only release feed for Liminal Suite for Android.

Liminal combines four focused display utilities:

- **Veil** — a black fake-standby overlay with swipe-to-dismiss and Peek.
- **Gaze** — a transparent touch lock with optional biometric release.
- **Ember** — selectable CPU, screen, and Wi-Fi wake-lock modes.
- **Dusk** — below-minimum dimming, light filters, schedules, and sunset automation.

## Install

Download the APK attached to the [latest release](https://github.com/massdex/liminal-android-releases/releases/latest). Android may ask you to allow installation from the app that opened the APK.

Version 1.13.0 and newer can check this feed from **Liminal > Home > App updates**. Liminal verifies the release checksum, package name, version code, and signing certificate before handing an update to Android's system installer.

The GitHub account was renamed from `yuval-mass` to `massdex` in August 2026. GitHub's verified repository redirects keep older Liminal versions connected to this same release history; current builds use the canonical `massdex` address directly.

## Integrity and privacy

- This repository contains no application source code.
- The full SHA-256 archive is attached to the latest release as `CHECKSUMS.sha256`.
- Every compatible update must be signed by certificate SHA-256 `918c80a2cc5ed5ab7d4aeffca51d5d28256beecef7dcf73df997f50af47fbf73`.
- Android always requires final user confirmation before installing an update.

Historical release notes were reconstructed from the retained signed APK archive and development record. Matching source snapshots were not retained for versions before 1.13.0.
