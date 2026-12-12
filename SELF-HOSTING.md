# Using the apps with your own Hearth

The Hearth apps and Hearth Talk work with any Hearth server: on the
sign-in screen, type your server's address. Nothing in the apps is tied
to one server. This page is for building the apps yourself, with your
own identifiers, so they can receive your server's push notifications
and be installed on your devices. Running the server itself is in the
[hearth repository's SELF-HOSTING.md](https://github.com/ifedan-ed/hearth-server/blob/main/SELF-HOSTING.md).

## What the server needs

- Hearth with HTTPS, as its SELF-HOSTING.md sets it up.
- Talk on (`TALK: "true"`), and LiveKit for calls (`CALLS_LIVEKIT_URL`,
  `CALLS_LIVEKIT_API_URL`, `CALLS_LIVEKIT_KEY`, `CALLS_LIVEKIT_SECRET`).
- For push notifications and calls that ring a closed app:
  - Apple: an APNs key from your Apple developer account
    (`PUSH_APNS_KEY_FILE`, `PUSH_APNS_KEY_ID`, `PUSH_APNS_TEAM_ID`), the
    Hearth app's bundle identifier as `PUSH_APNS_TOPIC` and Hearth
    Talk's VoIP topic (its identifier followed by `.voip`) as
    `PUSH_APNS_VOIP_TOPIC`.
  - Android: a Firebase project with both apps in it, and its service
    account key as `PUSH_FCM_SERVICE_ACCOUNT_FILE`.

The administration guide's [phone apps](https://github.com/ifedan-ed/hearth-server/blob/main/docs/manual/admin/apps.md)
page has the details, including offering your builds for download from
Hearth.

## Building with your own identifiers

1. Choose bundle identifiers of your own (the repository's are its
   maintainers'). Change them in `apple/project.yml`,
   `android/app/build.gradle.kts`, `android/talk/build.gradle.kts` and
   `fastlane/Fastfile`.
2. Apple: set your team in `apple/project.yml`, generate the project
   with XcodeGen, and build in Xcode. The App Group and Keychain group
   the two apps share follow from the identifiers.
3. Android: put your Firebase `google-services.json` somewhere outside
   the repository and build with `-Phearth.push=<its path>`
   (`-Phearth.push=off` builds without push). `-Phearth.distribution=direct`
   keeps the in-app updater for builds you offer from Hearth.
4. Release builds: `fastlane/Fastfile` signs, checks and uploads; its
   lanes read your signing keys from the environment, never from the
   repository.

## Updates

Builds offered from your Hearth (Administration, Get the apps) update
themselves when you publish a newer build there; store builds update
through the store.
