# ☕ Study Nook

A cozy study tracker for Android with an iOS-inspired look, built with Kotlin and Jetpack Compose.

## Features
- Pomodoro with progress ring, and stopwatch. The screen stays on while running
- Flashcards with flip quiz
- Calendar with events shown on the timer page the day before and on the day
- AI tab: ask questions, or get drawn lessons with voice (Gemini)
- Friends leaderboard for weekly study time
- Google or email sign-in with cloud sync
- Glass-style sliding tab bar, animations, five accent colours, light and dark mode
- Soft rain, ocean wave and spa chime sounds
- In-app updates from GitHub Releases

## Setup
1. Create a Firebase project with the Android package `com.example.studynook` and add your debug SHA-1.
2. Enable Authentication (Google and Email/Password), Firestore and AI Logic (Gemini Developer API).
3. Add the repository secrets `GOOGLE_SERVICES_JSON` and `DEBUG_KEYSTORE_BASE64`. Never commit either one as a file.
4. Publish these Firestore rules:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{db}/documents {
    match /users/{u} { allow read, write: if request.auth.uid == u; }
    match /groups/{g}/members/{u} {
      allow read: if request.auth != null;
      allow write: if request.auth.uid == u;
    }
  }
}
```

5. For AI on each device: copy the setup code in the AI tab and add it under Firebase App Check > Manage debug tokens. Keep codes private.

## Build and update
Every push to `main` builds the APK and publishes a release. In the app, open **Settings > Check for updates**. The repository must be public for this to work.
