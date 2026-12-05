# Synaptic Workbench updates

Update files for the Synaptic Workbench desktop app. The app downloads them by itself.

- `<system>/stable/latest.json` names the current release of a system and is signed.
- `manifests/` and `objects/` hold each release's file list and its files, in compressed chunks of at most
  5 MiB that are named by their SHA-256.

The app installs a release only when it is signed with a key built into the app, and checks every file against the
signed list. These files are written by the app's publishing script; nothing here is edited by hand.
