# Broast Al Masi — Restaurant Management

Single-page web app (SAR). Open `index.html` in a browser or host the folder on any static host. Logo and favicon live in `public/assets/`.

**Sign in:** pick a profile card (or use a username) and enter the password/PIN. Default admin: `Admin` / `1234` — change it in Settings → Manage Users & Passwords.

| Role | Can do |
|---|---|
| Admin | Everything: dashboard, ledger, add entries/categories, salaries & advances, manage users, export, backup |
| Partner / Manager View | Dashboard, daily/monthly ledger + CSV export, add entries (no salary names, no user management) |
| Staff Entry Only | Add today's sales & expenses; see only their own entries from today |

Every entry records who added it. Data is stored in the browser's `localStorage` — download a backup regularly. Passwords are a convenience lock, not bank-grade security.
