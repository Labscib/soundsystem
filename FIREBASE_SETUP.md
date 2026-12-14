# Firebase live-room setup

The site remains static on GitHub Pages. Firebase Realtime Database syncs the
playlist and mixer, and Firebase Storage holds uploaded audio/video so other
operators can play it.

## Configure Firebase

1. Create a Firebase project and register a Web app.
2. Enable **Realtime Database** and **Cloud Storage** in that project.
3. Copy the Web app config from Firebase project settings into `firebaseConfig`
   near the top of the script in `index.html`. Use the exact `databaseURL` and
   `storageBucket` values shown in Firebase.
4. Publish the site with GitHub Pages.
5. In Firebase, publish the rules from `database.rules.json` to Realtime
   Database and `storage.rules` to Cloud Storage.
6. Open the published site and select **Start live room**. Copy the invite link
   and send it to the other operator. Opening that link joins the same room.

The Firebase Web app config is public in a static site; do not put service
account credentials or other private keys in the site.

## Access and limits

The room ID in the invite link is a random, 192-bit bearer key. Anyone with the
link can read and change that room, control playback, and upload media. Do not
post invite links publicly. The included Storage rules limit each upload to
250 MB and permit audio plus MP4 video. Firebase usage and storage are subject
to the limits and billing settings of your Firebase project.
