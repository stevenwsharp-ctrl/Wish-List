# Steven's Christmas List

A one-page gift list for GitHub Pages.

- On load, the site asks: **Steven** or **Guest**.
- **Steven** sees all gifts. Steven can paste a link, add details, edit, and delete. Steven does not see the purchased status, so gifts stay a surprise.
- **Guest** sees all gifts and the purchased status. A guest can check a gift as purchased (with an optional name).

## 1. Put the site on GitHub Pages

1. Make a new public repository, for example `Wish-List`.
2. Upload `index.html` and `README.md` to the repository root.
3. Go to **Settings → Pages**. Set **Source** to `Deploy from a branch`, branch `main`, folder `/ (root)`. Click **Save**.
4. After 1–2 minutes, the site is at `https://<your-username>.github.io/Wish-List/`.

Without step 2 below, the site runs in **demo mode**. Demo mode saves items in your browser only. Guests do not see them.

## 2. Turn on sharing (free Firebase database)

GitHub Pages cannot save data. Firebase stores the list so all visitors see the same gifts and checkmarks.

1. Go to https://console.firebase.google.com and click **Create a project**. (Google Analytics is not necessary.)
2. In the left menu, open **Build → Realtime Database**. Click **Create Database**. Select a location. Select **Start in test mode**.
3. Open the **Rules** tab. Replace the rules with this text, then click **Publish**:

   ```json
   {
     "rules": {
       "items": {
         ".read": true,
         ".write": true
       }
     }
   }
   ```

4. Go to **Project settings** (gear icon) → **General** → **Your apps**. Click the web icon `</>`. Give the app a name. Do not set up hosting.
5. Copy the values from `firebaseConfig` into `FIREBASE_CONFIG` near the top of the script in `index.html`. Make sure that `databaseURL` has a value. If it is missing, copy the URL from the top of the Realtime Database page.
6. Upload the changed `index.html` to GitHub.

## 3. Optional: add a PIN for Steven

In `index.html`, set `const STEVEN_PIN = "1234";` (use your own number).

## Security note

The Firebase rules above let anyone who has the link read and change the list. The PIN only stops casual clicks; a person who reads the page source can find it. This is usually acceptable for a family gift list. Do not put private data in the list.
