# iOrienteering Live

Static live GPS tracking and race replay app for GitHub Pages. A race shortcode (for example, `IwL67F3`) is the shared session key. Runners open the app link with `?code=IwL67F3&mode=runner`, start GPS, and viewers open the same code to see current positions, route trails, and saved session playback.

## Enable cross-device live sync

The app needs a Firebase project to share live positions and history across devices:

1. Create a Firebase project, add a Web app, and copy its Firebase config.
2. Enable **Authentication → Sign-in method → Anonymous**.
3. Create a **Cloud Firestore** database.
4. In Firebase Authentication settings, add the GitHub Pages host (for example, `narongthape-stack.github.io`) as an authorized domain.
5. In the app, choose **Firebase**, paste the Web config JSON, and connect. Repeat on each runner/viewer device using the same project.
6. Have all participants connect to the same iOrienteering shortcode. The app can generate a runner link containing that code.

Without Firebase, the map syncs only between tabs on the same browser. GPS requires HTTPS and location permission. The app tracks GPS separately; iOrienteering QR/checkpoint results do not provide continuous GPS positions to this page.

## Firestore rules for public race sessions

Enable Anonymous Authentication, then use rules that allow any signed-in anonymous app user to read public race data, while allowing each device to write only sessions it created. Race data and runner locations are public to anyone using the app, so do not use this setup for private events or sensitive tracking.

```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function signedIn() {
      return request.auth != null;
    }
    match /events/{race}/runners/{runnerId} {
      allow read: if signedIn();
      allow create, update: if signedIn()
        && request.resource.data.ownerUid == request.auth.uid;
      allow delete: if signedIn() && resource.data.ownerUid == request.auth.uid;
    }
    match /events/{race}/sessions/{sessionId} {
      allow read: if signedIn();
      allow create: if signedIn()
        && request.resource.data.ownerUid == request.auth.uid;
      allow update: if signedIn()
        && resource.data.ownerUid == request.auth.uid
        && request.resource.data.ownerUid == request.auth.uid;
      match /tracks/{runnerId} {
        allow read: if signedIn();
        allow write: if signedIn()
          && get(/databases/$(database)/documents/events/$(race)/sessions/$(sessionId)).data.ownerUid == request.auth.uid;
        match /points/{pointId} {
          allow read: if signedIn();
          allow write: if signedIn()
            && get(/databases/$(database)/documents/events/$(race)/sessions/$(sessionId)).data.ownerUid == request.auth.uid;
        }
      }
    }
  }
}
```

Saved session tracks are written as individual GPS point documents, so long runs do not exceed Firestore's per-document size limit. Without configured Firebase, finished runs are retained locally in that browser for replay.
