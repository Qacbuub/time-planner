# My time planner: installable app with Firebase

This is the installable version of the time planner. It works with no internet and saves your data to your own Firebase project, so your phone and computer stay in sync. The code holds no personal data: your schedule, place and habits live only in your Firebase project and on your devices.

## Files
- index.html: the app
- sw.js: lets the app open with no internet
- manifest.json, icon-192.png, icon-512.png: let your phone install it like an app
- firestore.rules: the security rules for your Firebase database

## 1. Set up Firebase (free)
1. In the Firebase console, open your project.
2. Build > Authentication > Get started > Sign-in method: turn on Email/Password.
3. Build > Firestore Database > Create database (production mode, any nearby location).
4. In Firestore, open the Rules tab, replace everything with the contents of firestore.rules and tap Publish.
5. Project settings (gear icon) > General > Your apps: add a Web app if there is none. Copy the apiKey and projectId from its config.

## 2. Install it on your phone
Open the app's address in Chrome, tap the menu, then "Install app" or "Add to Home screen". Chrome installs it as a real Android app.

## 3. Connect it
In the app, open Settings and find Cloud sync. Paste the web API key and project ID, tap Save project, then Create account the first time. On other devices, tap Sign in with the same email and password.

## 4. Bring your schedule over
In the Claude version, open Settings > Backup and tap Copy my data. In the installable app, paste it into Settings > Backup and tap Restore from backup. That also brings your prayer place.

## 5. Optional: an APK file
If you want an APK file to share or keep, open pwabuilder.com, enter the app's address, and choose Android to download a package.
