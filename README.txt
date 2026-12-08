OUR LITTLE WORLD — PHONE-BROWSER PWA STARTER

What this is:
- A mobile-friendly installable web app (PWA) prototype.
- Notes, diary entries and mood are saved in the browser on THIS phone only.
- It is not yet a real shared two-account app. No email/password or cloud sync is connected in this version.

How to publish from an Android phone:
1. Extract this ZIP on your phone.
2. Open https://github.com in Chrome and sign in/create an account.
3. Create a new PUBLIC repository named our-little-world (GitHub Pages is easiest with a public repo on free accounts).
4. Upload index.html, manifest.webmanifest, sw.js and icon.svg to the repository root.
5. In the repository, open Settings > Pages.
6. Under Build and deployment, choose Deploy from a branch; select main and /(root), then Save.
7. Wait for GitHub Pages to publish. Open the Pages URL in Chrome on Android.
8. In Chrome, tap ⋮ > Install app (or Add to Home screen).

Important:
- Keep this repository public only if you are comfortable with the app's static source being public. Do not put passwords, private photos, Firebase secret keys, or personal diary content in the repository.
- Entries in this prototype stay in the local browser storage. They do not sync between partners.
- A secure shared version requires Firebase project setup, Authentication, Firestore rules and integration. This needs separate configuration.
