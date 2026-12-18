# Corsano SEI Hub — releases

The files the SEI Hubs fetch when the Corsano portal orders an update.

    hub/app.manifest     manifest of the hub app, signed with the Corsano release key
    hub/app.apk          the hub app (com.corsano.seihub)

Current hub app: **0.1.11** (versionCode 13).

GitHub only carries the files. A hub installs the app only if the manifest is signed by the
Corsano release key, names this exact APK (SHA-256), and is newer than what the hub runs; Android
installs it only if the APK is signed like the installed app.
