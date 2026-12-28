# SIITE School Manager: setup

## 1. Firebase
1. Go to console.firebase.google.com and create a project.
2. Build > Authentication > Sign-in method: enable **Email/Password**.
3. Build > Firestore Database: create a database in production mode.
4. In Firestore > Rules, paste everything from `firestore.rules` and click **Publish**.
5. Project settings > Your apps > Web app (`</>`): copy the config values into the `config` line in `index.html`.

## 2. GitHub Pages
1. Create a repository and upload `index.html`.
2. Settings > Pages > Deploy from a branch > `main` / root > Save.
3. In Firebase > Authentication > Settings > Authorized domains, add `YOURNAME.github.io`.

## 3. First admin
1. Open your site and click **Create account**.
2. In Firestore, open `users`, your document, and change `role` from `pending` to `admin`.
3. Reload. You can now approve other people in the **Users** tab.

## Before real use
- Test with made-up students first.
- Never put student data in the GitHub repository.
- Photos are shrunk and stored in Firestore, so no paid Storage plan is needed for them.
