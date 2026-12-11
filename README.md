# Synaptic Workbench updates

Update files for the Synaptic Workbench desktop apps and the Android app. The apps download them by themselves.

- `<system>/stable/latest.json` names the current release of a system and is signed.
- `manifests/` and `objects/` hold each release's file list and its files, in compressed chunks of at most
  5 MiB that are named by their SHA-256.

An app installs a release only when it is signed with a key built into the app, and checks every file against the
signed list. The Android app's release is its APK, cut into the same chunks (`android/stable/latest.json`).
These files are written by the app's publishing script; nothing here is edited by hand.
