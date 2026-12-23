# Zohara Link

The Zohara OS companion app: pairs an Android phone with a Zohara Linux
desktop over the local network (mDNS discovery + TLS) for shared
clipboard, file transfer, notification mirroring, and remote input.

- `app/` — the Android app (Kotlin, Jetpack Compose),
- `linux-daemon/` — `zohara-linkd`, the Rust daemon it pairs with (Tokio +
  rustls + rcgen + mdns-sd; rewritten 2026-09-23 from an earlier Python
  prototype — no Python involved anymore). Note there is a *second*,
  separate `zohara-connectd` Rust crate in the main
  [zohara](https://github.com/Zohaib8090/zohara) repo, which is still an
  unimplemented skeleton; this repo's `zohara-linkd` is the one working
  server side of the protocol today. Worth reconciling the two at some
  point rather than maintaining both.

Formerly "Zohara Connect" — renamed to avoid colliding with KDE Connect,
which this replaces on Zohara OS, and to match the "Phone Link" language
Windows uses for the same kind of feature.

## Status

Early prototype, not shipped on the ISO yet (install it from Settings > Zohara Link once it is on your update channel). The phone app updates itself ([docs/ANDROID.md](docs/ANDROID.md)); the project's rules and traps are in [CLAUDE.md](CLAUDE.md) and [GOTCHA.md](GOTCHA.md).
Since 2026-10-08 the connection is TLS with the phone **pinning the computer's certificate**, pairing is closed until you press
"Pair a phone" in Settings, the PIN is typed on the phone (never sent over the network), and phones reconnect with a stored token.
What is protected and what is not: [docs/SECURITY.md](docs/SECURITY.md). The daemon is tested end to end
(`linux-daemon/tests/e2e.py`); the Android changes have **not been compiled or run on a phone yet**.

**The pairing/status page lives inside `zohara-settings`**
(Personalization → Ecosystem → Zohara Link), not a standalone app — see
[zohara-settings/docs/UI-REDESIGN.md](https://github.com/Zohaib8090/zohara-settings/blob/main/docs/UI-REDESIGN.md)
for the design language and current status. That page will be the first
real client of this daemon's Unix socket IPC (below) beyond
`zohara-link-status`.

## Run the Android app locally

**Prerequisites:** [Android Studio](https://developer.android.com/studio)

1. Open Android Studio.
2. Select **Open** and choose this directory.
3. Allow Android Studio to fix any incompatibilities as it imports the project.
4. Debug builds are signed with a `debug.keystore` in the project directory (standard Android debug passwords). Put one there, or
   remove this line from `app/build.gradle.kts`: `signingConfig = signingConfigs.getByName("debugConfig")`.
5. Run the app on an emulator or physical device. No API key is needed.

## Run the Linux daemon locally

See [linux-daemon/README.md](linux-daemon/README.md).

## License

Copyright (c) 2026 Zohaib Baig. Released under the [MIT No-AI License](LICENSE): the MIT terms plus one restriction.
You may use, copy, change and share this project, but you may not train AI models on it or feed its code to AI tools.
Because of that restriction it is not the standard MIT License and not open source by the usual definition.

Versions released before this change stay under their earlier license (MIT or GPL-3.0-or-later).

The texts of the earlier licenses are in [licenses/earlier](licenses/earlier).
