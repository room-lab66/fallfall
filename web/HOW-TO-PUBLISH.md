# Put FallFall online (Firebase, free plan)

You do this once, on a computer. About 15 minutes.

## A. Create the Firebase project (in the browser)
1. Go to https://console.firebase.google.com and sign in with your Google account.
2. Click **Create a project** (or **Add project**). Name it, for example `fallfall`. You can turn Google Analytics off. Click **Create**.
3. In the left menu open **Build > Realtime Database** and click **Create Database**.
   - Location: pick the one closest to your players (for Bangladesh: **Singapore (asia-southeast1)**).
   - Security rules: choose **Start in locked mode**. (The game's own rules get uploaded in step C.)
4. Click the **gear icon > Project settings**. Under **Your apps**, click the web icon **</>**.
   - App nickname: `FallFall`. You don't need to tick Hosting here. Click **Register app**.
   - You'll see a `firebaseConfig` block. Keep this page open.

## B. Put your settings into the game folder
5. Open `public/firebase-config.js` in any text editor and replace each `PASTE...` value with the matching value from `firebaseConfig` (apiKey, authDomain, databaseURL, projectId, appId).
   - If `databaseURL` is missing on that page, copy the address shown at the top of **Realtime Database** (it starts with `https://` and ends with `firebasedatabase.app` or `firebaseio.com`).
6. Open `.firebaserc` and replace `PASTE_PROJECT_ID` with your project ID (also shown in `firebaseConfig` as `projectId`).

## C. Upload it (on your computer)
7. Install **Node.js** (the LTS version) from https://nodejs.org.
8. Open a terminal (Windows: Command Prompt or PowerShell) and run:
   `npm install -g firebase-tools`
9. Run `firebase login` and sign in with the same Google account.
10. In the terminal, go into this FallFall folder (the one with `firebase.json`), for example `cd Downloads/FallFall-firebase`.
11. Run `firebase deploy`
    When it finishes it shows a **Hosting URL** like `https://your-project-id.web.app`. That's your game link. Share it with friends.

## Updating later
Replace the files with the new ones I send you (keep your `public/firebase-config.js` and `.firebaserc`), then run `firebase deploy` again. Everyone gets the new version on their next visit.

## Switching it off
- **Take the whole site offline:** `firebase hosting:disable` (visitors see "Site Not Found"). Run `firebase deploy` to bring it back.
- **Only stop online rooms, instantly:** Firebase console > Realtime Database > **Rules** > set both `.read` and `.write` under `rooms` to `false` > **Publish**. Run `firebase deploy` to put the game's rules back.

## Cost
The free (Spark) plan needs no card. Up to 100 phones can be connected at the same time. If a free limit is ever reached, Firebase pauses the app instead of charging.
