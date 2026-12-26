# Room Chat

## Firebase setup

1. In Firebase Console, open **Authentication → Sign-in method** and enable **Anonymous** and **Email/Password**.
2. In **Authentication → Users**, add the administrator account with **Add user** and copy its UID.
3. In **Firestore Database**, create `messengerAdmins/<admin-auth-user-uid>` with this boolean field:

   ```text
   enabled: true
   ```

The same UID must be used for the Auth account and the Firestore document. Servants sign in anonymously and choose a display name in the app.

## Deploy the security rules

The rules in this repository are not applied until they are deployed:

```bash
firebase deploy --only firestore:rules,storage:rules --project room-chat-90e4b
```

Install and authenticate the Firebase CLI first (`npm install -g firebase-tools`, then `firebase login`). Deploying these files is required before the new authentication and voice uploads work. The configured Firebase web API key is public configuration, not an administrator secret.
