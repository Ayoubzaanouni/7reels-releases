# 7Reels — releases

The Android app's published versions, used by its in-app updates. Nothing else lives here: the code is elsewhere.

- `latest.json`: the newest version (`versionCode`, `versionName`), its APK (`url`, `size`, `sha256`) and what's new
  (`notes`). The app checks it once a day and from *Mon espace → Vérifier les mises à jour*.
- `7reels-<version>.apk`: that version, signed with the app's release key (it installs over the previous one).
- `7reels.apk`: the same file under a fixed name, to install the app the first time.

Published automatically from the app's `main` branch. Each publish replaces the whole content (one commit), so old
APKs don't pile up.
