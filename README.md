# AEG CHAT releases

Download builds of the AEG CHAT app. The app checks the latest release here and updates itself.

## Publishing a new version

1. Create a new release with the tag `vX.Y.Z` (the same as `version` in the app's `app.json`).
2. Attach the APK file (its name must end in `.apk`).
3. Write what changed in the release notes. Add `[mandatory]` to require the update before the app can be used.

Code-only changes don't need a release here: they reach phones over the air.
