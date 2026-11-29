# FallFall

FallFall is a casual multiplayer snakes-and-ladders style board game with local play and Firebase-powered online rooms.

**Play online:** [https://fallfall-f18bd.web.app](https://fallfall-f18bd.web.app)

## Project contents

- `web/` — Firebase Hosting site, game source, sound and character assets, and Realtime Database rules.
- `android/` — Android WebView wrapper and launcher icon resources.
- `downloads/` — current Android APK and app icon.

## Update the hosted game

Install the [Firebase CLI](https://firebase.google.com/docs/cli), sign in to the Firebase account that owns the project, then from `web/` run:

```sh
firebase deploy
```

The checked-in `.firebaserc` points to the live Firebase project. Review `web/HOW-TO-PUBLISH.md` and `web/database.rules.json` before changing hosting or room access rules. `web/public/firebase-config.js` contains the web app's Firebase client configuration; it is used by the browser and is not a server credential. Keep private service-account keys and signing keystores out of this repository.

## Android app

Open `android/` in Android Studio and build the `app` debug APK, or use a local Gradle installation from that directory:

```sh
gradle assembleDebug
```

The supplied APK is a debug build for direct installation and testing. It is not signed for Play Store release. Create a private release signing key and build a signed release separately before publishing. The wrapper loads the hosted FallFall website, so web game updates appear without rebuilding the APK; Android wrapper or icon changes require a new APK.

## Licensing

Game source and artwork are included for this project. The background music's attribution is in `web/public/assets/sounds/MUSIC-CREDIT.txt`; review its terms before redistributing the music outside this project.
