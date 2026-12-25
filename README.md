# iOrienteering Live

Static live GPS tracking and race replay app for GitHub Pages. A race shortcode (for example, `IwL67F3`) is the shared session key. Runners open the app link with `?code=IwL67F3&mode=runner`, start GPS, and viewers open the same code to see current positions, route trails, and saved session playback.

## Firebase setup

The supplied Firebase Web app configuration is preloaded, so the app attempts anonymous sign-in and Firestore connection automatically. This browser config is public by design; it is not an access-control secret. Firestore rules enforce access. Restrict the Google API key's HTTP referrers to `https://narongthape-stack.github.io/*` and limit enabled APIs to those required by Firebase.

In the Firebase project `iorswu`:

1. Enable **Authentication → Sign-in method → Anonymous**.
2. Create a **Cloud Firestore** database.
3. Under **Authentication → Settings → Authorized domains**, add `narongthape-stack.github.io`.
4. Sign in to Firebase CLI with an account that has access to this project, then deploy the included rules from this repository:

   ```sh
   firebase deploy --only firestore:rules --project iorswu
   ```

5. Open the app using the same iOrienteering shortcode on all runner and viewer devices. Runner links include `?code=IwL67F3&mode=runner`.

`firestore.rules` lets anonymous-authenticated race participants read live race data and history. Each device may create and update only its own runner/session data. Do not replace these rules with public unrestricted writes: that would let anyone overwrite or inject locations into races. Location trails are shared with other participants using that shortcode, so runners should opt in before starting GPS. iOrienteering's own checkpoint results do not supply continuous GPS to this app.

Tracks are saved as individual point documents, avoiding Firestore's per-document size limit. If Firebase or its SDK cannot connect, the app reports local-only status and keeps finished replay history in that browser.

## Start device GPS tracking

The runner opens the tracker link for their race, confirms the same shortcode, and presses **Start GPS** on the Runner Beacon tab. This requests location permission from that device and sends its GPS points to the race. A viewer can press **Device location** to locate their own device on their map, but that viewer location is never uploaded as a runner track. Runner rows show the last GPS update; if the device stops sending, its last point remains visible and the status changes to offline.

Signing in to the separate iOrienteering app does not grant this website access to the phone's GPS or account. Automatic GPS sharing from that app would require an official iOrienteering integration/API that provides the runner's consented location. Until then, runners must open this HTTPS tracker link and explicitly start GPS here. Background GPS behavior depends on the phone's browser and operating system; keep the tracker open while running.
