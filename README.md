# Hearth apps

The native apps of [Hearth](https://github.com/ifedan-ed/hearth-server), a
self-hosted suite for files, mail, calendars, notes, chat and office
documents:

- Hearth for iPhone and iPad (SwiftUI) and for Android (Jetpack
  Compose): files with uploads that go on in the background, files kept
  offline, scanning, notes with ink, tasks, the Copilot, the library and
  reader, PDF reading, filling and signing, the bell's notifications, and
  your contacts and calendars in the phone's own apps.
- Hearth Talk for iPhone, iPad and Android: encrypted and standard
  chats with Markdown, threads, pins, voice messages and stickers; calls
  shown as the phone's own calls, group calls, breakout rooms and the
  call's whiteboard; meetings by their link.

Self-hosters: full documentation at https://docs.hearthsuite.cloud

<img src="fastlane/play/hearth/en-US/images/phoneScreenshots/2-files.png" alt="Files in the Android app: folders, a file and the New button" width="280">

Every app links one shared Rust library, hearth-core, which does
everything that is not drawing: signing in, every call to Hearth, the
offline database, sync and transfers, end-to-end encryption, and reading
and changing PDFs.

## Layout

    core/       hearth-core, the Rust library (a Cargo workspace)
    apple/      the Apple apps (Hearth and Hearth Talk)
    android/    the Android apps: Hearth (app/), Hearth Talk (talk/) and
                the library both use (shared/)
    ci/         the scripts every build machine runs
    fastlane/   the release lanes
    flows/      UI flows for the phone apps (Maestro)
    design/     the design tokens and mockups

## Using them

The apps sign in to any Hearth server by its address.
[SELF-HOSTING.md](SELF-HOSTING.md) says how to build them with your own
identifiers, push keys and server address. The developer documentation
is in docs/: [development](docs/development.md) (the layout, the core's
crates, building and testing), [the Android apps](docs/android.md),
[the Apple apps](docs/apple.md) and [release builds](docs/release.md).

## Building and testing

The apps are published in the stores and from Hearth; you do not need to
build them to use them. Hearth's PDF engine, which the core links for
PDF reading and editing, is not included in this repository, so a full
build needs it from elsewhere (ci/pdf-engine.sh, PDF_ENGINE_CHECKOUT).

The Apple apps build in Xcode from `apple/project.yml` (XcodeGen). The
workflows in `.github/workflows` run the lanes of `ci/lanes` on GitHub's runners.

## Licence

GNU Affero General Public License, version 3 or later (LICENSE); copies
taken before 15 December 2026 stay MIT. Third-party libraries keep their
own licences (NOTICE):
the PDF engine (MIT OR Apache-2.0), Readium (BSD-3-Clause), LiveKit's
SDKs (Apache-2.0), UniFFI (MPL-2.0) and the crates and packages in the
lock files.
