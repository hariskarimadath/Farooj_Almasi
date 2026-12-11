# Broast Al Masi — Restaurant Management

Mobile-first accounting app (SAR) with **live cloud sync** (Firebase Auth + Firestore). Hosted as a static site (GitHub Pages: `main` / root).

| Role | Can do |
|---|---|
| Admin | Everything: dashboard, ledger, add entries/categories, salaries & advances, manage users, export, backup |
| Partner / Manager View | Dashboard, daily/monthly ledger + CSV export, add entries (salary totals only, no names) |
| Staff Entry Only | Add today's sales & expenses; see only their own entries from today |

Every entry records who added it, and appears on every signed-in phone within a moment. Works offline on the shop phone and syncs when the connection returns.

## One-time Firebase setup
1. **Authentication → Sign-in method → Email/Password → Enable.**
2. **Firestore Database → Create database** (production mode, any region).
3. **Firestore → Rules** → paste the contents of `firestore.rules` → **Publish**.
4. Open the site and complete **First-time setup** (creates the Admin). Do this right after publishing the rules.
5. Settings → Manage Users to add Staff / Partner logins.

The `firebaseConfig` in `index.html` is public by design; access is controlled by the rules in `firestore.rules`.
