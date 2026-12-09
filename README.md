# Six-Sport Round Robin: live scoreboard

A one-page live scoreboard for a 9-team, 36-match round robin (platform tennis, billiards, darts, shuffleboard, ping pong, sim golf). Anyone with the link can enter scores from their phone and everyone's screen updates live.

- `index.html`: the whole site (teams and schedule are built in)
- `firestore.rules`: database security rules (paste into Firebase)

## Setup (about 10 minutes, one time)

### 1. Create the free database (Firebase)
1. Go to https://console.firebase.google.com, choose **Create a project**, name it (e.g. `round-robin`). Google Analytics can be turned off.
2. In the left menu: **Build > Firestore Database > Create database**. Pick any location, choose **Start in production mode**.
3. Open the **Rules** tab, replace everything with the contents of `firestore.rules`, and click **Publish**.
4. Go to **Project settings** (gear icon) > **Your apps** > the **</>** (Web) button. Register an app (any nickname, no Hosting needed). Copy the `firebaseConfig` values it shows.
5. In `index.html`, find `window.FIREBASE_CONFIG` near the bottom and paste in the values (`apiKey`, `authDomain`, `projectId`, and so on).

The Firebase web config is not a secret; it's meant to be in the page. The rules file is what limits writes to valid match results.

### 2. Publish on GitHub Pages
1. Create a new **public** repository on GitHub and upload `index.html` (and this README and `firestore.rules`).
2. In the repository: **Settings > Pages > Build and deployment**, Source **Deploy from a branch**, Branch **main**, folder **/ (root)**, Save.
3. After a minute the site is live at `https://<your-username>.github.io/<repo-name>/`. Send that link to everyone.

## Using it
- **Standings** tab: live table (win = 1, tie = ½; ties broken by head-to-head once the tied teams have all played each other, then wins).
- **Schedule** tab: tap a match to enter or change its score. "Your name" is remembered on that phone and shown as who saved it.
- Clearing or correcting a result is allowed for everyone, so tell players to only enter their own matches.

## Resetting for another tournament
Delete the `results` collection in the Firebase console (Firestore Database > Data).
