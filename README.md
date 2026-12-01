# XTRIO MOVIES — Step 1 starter

A Firebase-backed website starter with a member catalogue, HTML5 video player, and admin content panel. Includes a small Android WebView wrapper source. This is a deployable foundation, not a finished subscription/payment product.

## Included
- `user.html` / `user.js`: email/password registration and sign-in, movie catalogue, search, free/premium gate, HTML5 player.
- `admin.html` / `admin.js`: admin-only content publishing and deletion.
- `firestore.rules` and `storage.rules`: server-enforced access controls.
- `android/`: minimal Android WebView wrapper source.
- `scripts/grant-admin.js`: trusted local script to assign the admin custom claim.

## 1. Create and configure Firebase
1. Create a Firebase project at https://console.firebase.google.com/.
2. Register a Web app and copy its config into `firebase-config.js`.
3. Enable **Authentication → Sign-in method → Email/Password**.
4. Create **Firestore Database** and **Storage**.
5. Publish `firestore.rules` in Firestore Rules and `storage.rules` in Storage Rules.
6. In Authentication settings, add your deployed website domain to **Authorized domains**.
7. For local testing, serve the folder from localhost (not by double-clicking HTML). For example, install Node.js then run `npx serve .` in this folder.

## 2. Create the first admin securely
Admin privileges are **not** selected by a browser form. They are assigned using the Firebase Admin SDK from a trusted computer.

1. Create a user account once using `user.html`.
2. Copy that account's UID from Firebase Console → Authentication → Users.
3. In this project folder run:
   - `npm install firebase-admin`
   - Set `GOOGLE_APPLICATION_CREDENTIALS` to the path of a Firebase service-account JSON downloaded from Project settings → Service accounts. Keep this file private and OUTSIDE your website folder/repository.
   - `node scripts/grant-admin.js YOUR_USER_UID`
4. Sign out and sign in again on the website/admin page.

Never upload a service-account JSON or private key to Firebase Hosting or GitHub. The script only runs locally with trusted credentials.

## 3. Publish website
Use Firebase Hosting or another HTTPS static host. Upload the website files (`user.html`, `admin.html`, `*.js`, `style.css`, `manifest.json`). Do not upload service-account credentials or local secrets.

## 4. Add content responsibly
In `admin.html`, add a title, HTTPS poster URL, HTTPS video playback URL, genre, access tier, and a rights/licence note. Only publish videos you created, own, have written distribution permission for, or that are public domain / properly licensed for streaming. Follow the licence attribution and commercial-use requirements. Do not assume that a trailer, a TMDB listing, or a publicly reachable URL gives you streaming rights.

For production, prefer a private video host/CDN with signed playback URLs and domain restrictions. A URL entered in the admin panel is not itself DRM; users with access may be able to copy a direct URL. `controlsList="nodownload"` is only a browser hint, not copy protection.

## 5. Premium access
This starter supports an admin-managed `users/{uid}.plan` field. Playback URLs are stored separately in `playback/{movieId}` and Firestore Rules protect them by membership tier. The user cannot edit their own plan because Firestore rules deny it. The admin can set a user's plan to `premium` in Firebase Console or a future admin membership screen. Do not treat a client-side payment success message as proof of payment. Before accepting real payments, implement server-side payment verification and webhook handling.

## 6. Android
The `android/` folder contains a minimal Android Studio WebView wrapper. First deploy the website over HTTPS, then set `SITE_URL` in `android/app/src/main/java/com/xtrio/movies/MainActivity.kt` to your hosted `user.html` URL. Open the `android/` folder in Android Studio, sync Gradle, and build. This is a wrapper around the website; native billing, offline downloads, push notifications, and Play Store compliance are not included in Step 1.

## Troubleshooting
- `auth/unauthorized-domain`: add your domain under Firebase Authentication → Settings → Authorized domains.
- `auth/operation-not-allowed`: enable Email/Password sign-in.
- `permission-denied`: publish the included rules and verify the user has an admin claim where required.
- Admin page says no permission: run the grant-admin script, then sign out/in. Admin claims are refreshed on login.
- Empty catalogue: publish a title from the admin panel after configuring Firebase.

## Important security notes
- Firebase web config is public by design; security comes from Authentication and Rules.
- Do not place service-account keys, payment secrets, or private API keys in browser JavaScript.
- Firestore rules protect the database. Hiding a button in HTML is not security.
- Use HTTPS and licensed video sources only.

\n## Step 2 — Admin management\n\n- Search registered member records by email or Firebase UID.\n- Set membership to `premium` or `free`.\n- Set member status to `blocked` or `active`; Firestore rules deny blocked users access to the catalogue and playback.\n- Upload JPEG/PNG/WebP poster images to Firebase Storage (maximum 5 MB).\n- Dashboard displays title, user and premium-member counts.\n- New user profiles receive `status: "active"`. Older Step 1 profiles without a status field remain active.\n\n**Important:** The browser admin panel does not disable a Firebase Authentication account itself. Blocking denies Firestore catalogue and playback access and signs the member out after their profile is checked. Full Auth account disabling requires a trusted server/Cloud Function using the Firebase Admin SDK; never expose Admin SDK credentials in browser code.\n\nPublish the updated `firestore.rules` and `storage.rules` in Firebase Console before testing Step 2.\n