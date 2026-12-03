# TVZap TV

Native Android TV fork of Jellyfin for the TVZap catalog, retaining upstream
licenses and the remote-control UI. Default server:
`https://147.15.15.28/tvzap-jellyfin`.

Application ID: `br.com.tvzap.tv` (debug builds append `.debug`).

Channels/radios use the server's M3U tuner. Saimo films use STRM/NFO references.
The original TVZap remains available independently. BingeBang embeds do not
provide a native stream URL and are excluded from native playback.

Build: JDK 21, Android SDK 37.0, `./gradlew :app:assembleDebug`.
The `TVZap APK` workflow publishes a test APK artifact. No user credentials or
signing keys are stored in this fork.
