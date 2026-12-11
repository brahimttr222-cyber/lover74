# LOVE MATCH — Step 1–4 foundation

## Setup
1. `flutter create --org com.lovematch --project-name love_match .`  (generates android/ and ios/)
2. `dart pub global activate flutterfire_cli && flutterfire configure`  (creates lib/firebase_options.dart)
3. `flutter pub get && flutter gen-l10n`
4. In Firebase console enable Email/Password auth, Firestore, Storage, Functions (Blaze plan), Cloud Messaging.
5. `cd functions && npm install`
6. `firebase functions:secrets:set LIVEKIT_API_KEY` and `LIVEKIT_API_SECRET`; set `LIVEKIT_URL` in functions/.env
7. `firebase deploy --only firestore:rules,storage,functions`
8. `flutter run`

## Security model
- `adult` custom claim is set only by `completeProfile` (server-side age check). Every rule requires it.
- Matches, calls: no client writes. Likes: client create only, strict shape. Messages/images: only matched, active, non-blocked users.
- Calls: `startCall` verifies the match; only the callee can `respondCall`; `getCallToken` refuses until status == accepted.
- Reports are write-only for users; moderators (custom claim `moderator`) review them.

## Step 6 — Messaging: extra setup
- Deploy indexes too: `firebase deploy --only firestore:rules,firestore:indexes,storage,functions`
- Android 13+: add `<uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>` to AndroidManifest.xml.
- iOS: enable Push Notifications + Background Modes (Remote notifications) in Xcode, upload an APNs key in Firebase console,
  and add `NSPhotoLibraryUsageDescription` to Info.plist (image sharing).
