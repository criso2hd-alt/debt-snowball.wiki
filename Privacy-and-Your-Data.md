# Privacy and Your Data

Short version: **nothing about your money ever leaves your machine.**

---

## What the app does not do

- **No bank connection.** There is no Plaid, no open banking, no screen
  scraping. You type your balances in.
- **No card numbers.** There is no field for one, anywhere.
- **No account, sign-up, or cloud.** There is nothing to breach.
- **No analytics, telemetry, crash reporting, or ads.**
- **No third-party requests on load.** The support banner draws its own button
  rather than loading Buy Me a Coffee's CDN image, so opening the app contacts
  nobody.

## The one request it can make

**Settings → Check for updates**, when you press it.

It asks `api.github.com` for the version number of the latest release. That
request necessarily reveals your IP address to GitHub, as any web request does.
It sends **nothing** about your plan — no balances, no account names, no totals,
no identifier.

It is manual specifically so this is your choice and not a background event.
There is no launch ping and no polling.

---

## Where your data actually lives

### Browser version

Your browser's `localStorage`, under the key `debt-snowball-state`, scoped to
the site you loaded it from. Clearing site data deletes it.

This applies to the hosted version at
[criso2hd-alt.github.io/debt-snowball](https://criso2hd-alt.github.io/debt-snowball/)
too. GitHub serves the page — static HTML, CSS and JavaScript — and then plays
no further part. Your figures are typed into a page already running on your
machine and are written to your own browser's storage. **Nothing you enter is
ever sent back to GitHub or anywhere else.** You can confirm this in the Network
tab of your browser's developer tools: after the page loads, there is no further
traffic.

### Desktop app

A JSON file in your user profile:

| OS | Location |
|---|---|
| Windows | `%LOCALAPPDATA%\DebtSquasher\debt-squasher-data.json` |
| macOS | `~/Library/Application Support/DebtSquasher/debt-squasher-data.json` |

Written with owner-only permissions. Contains your plan and the password hashes
for the accounts you created.

Override with `--data-dir=`:

```
DebtSquasher.exe --data-dir=D:\MyPlans\household
```

### Backups

**Data → Save current plan** writes `DebtSquasherData.dat` next to the
executable. It contains **your plan** — balances, card names, cardholder names.
It does not contain usernames or passwords.

⚠️ **Never share this file, and never include it when passing the app to
someone else.** It is the one file in the whole system that would expose your
finances.

It is a plain JSON file, so you can read it in a text editor to confirm exactly
what it holds.

---

## The LAN server explained

The desktop builds run a small web server so that other devices in your home —
a partner's laptop, a phone — can open the same plan.

Things worth knowing:

- It binds to `0.0.0.0`, meaning it is reachable from your local network. If
  Windows Firewall asks, choose **Private networks only**.
- It is **password protected**. The starter `admin` / `admin` must be replaced
  on first sign-in before any figures are shown.
- Passwords are stored as salted `scrypt` hashes, never in plain text.
- Sessions expire after 12 hours. Repeated failed logins are rate-limited.
- Cross-origin write requests are rejected.
- **It is plain HTTP, not HTTPS.** On a home network behind a router this is a
  reasonable trade. Do not run it on public or shared Wi-Fi, and do not port
  forward it to the internet — it is not built to be exposed.
- Everyone who signs in shares **one plan**. There is no per-user separation
  within an install.

The server stops on its own about 15 seconds after the last browser window
closes, so it is not sitting there listening after you think you have quit.

---

## Uninstalling completely

**Browser.** Clear site data for wherever you loaded it, or run
`localStorage.removeItem("debt-snowball-state")` in the console.

**Desktop.**

1. Quit the app.
2. Delete the executable.
3. Delete the data directory (`%LOCALAPPDATA%\DebtSquasher` or
   `~/Library/Application Support/DebtSquasher`).
4. Delete any `DebtSquasherData.dat` backups you made.

Nothing else is written. No registry keys, no services, no scheduled tasks, no
files outside those paths.

---

## Verifying any of this yourself

The whole app is open source, and this is exactly the kind of claim you should
not take on trust.

- Watch the network. Open your browser's developer tools, go to the Network tab,
  and use the app. You will see requests to the local server and nothing else
  until you press *Check for updates*.
- Read the code. The only outbound `fetch` in the entire application is in
  [`app/lib/release.ts`](https://github.com/criso2hd-alt/debt-snowball/blob/main/app/lib/release.ts).
  Search the source for `fetch(` and check for yourself.
- Build it yourself. `npm ci && npm run build:exe` produces the executable from
  the source you just read.

---

## A note on the repository

No real financial data appears anywhere in this project's source or history. All
sample figures in the code, tests, screenshots and documentation are fictional.

Data files (`.dat`, the JSON store, build output) are excluded from version
control. If you fork this and add your own plan, check `git status` before
committing — that is the one realistic way to leak your own numbers.
