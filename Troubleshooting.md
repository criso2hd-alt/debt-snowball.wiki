# Troubleshooting

---

## Installing and starting

### Windows says "Windows protected your PC"

Expected. The build is not code-signed, so SmartScreen warns about an unknown
publisher.

Click **More info**, then **Run anyway**.

If you would rather not trust an unsigned binary — a reasonable position — build
it yourself:

```bash
git clone https://github.com/criso2hd-alt/debt-snowball.git
cd debt-snowball
npm ci
npm run build:exe
```

### macOS says the app cannot be opened

Gatekeeper, same cause. Follow the steps in
[MAC_EXECUTABLE.md](https://github.com/criso2hd-alt/debt-snowball/blob/main/MAC_EXECUTABLE.md).
The launcher applies an ad-hoc local signature; you may still need to allow it
once in **System Settings → Privacy & Security**.

### The console opens and closes immediately

Usually the port is taken. The app tries 8787 and the next ten ports. Force one:

```
DebtSquasher.exe --port=9000
```

Run it from a terminal rather than double-clicking, so the error stays visible.

### The browser did not open

Open it yourself. The console prints the address, normally
`http://127.0.0.1:8787`.

### It stopped on its own after a couple of minutes

By design. If no browser window connects within two minutes of launch, the
server assumes it was started by mistake and quits.

If you want it running without a browser open — as an always-on server for the
household — start it with:

```
DebtSquasher.exe --keep-running
```

### It closed while I was still using it

The server stops about 15 seconds after the last browser window closes. If you
closed one tab but expected another to keep it alive, check that tab is really
still open and pointed at the app.

A page reload is fine — the grace period is deliberately long enough to survive
one.

---

## Signing in

### I forgot the admin password

Reset it from a terminal:

```
DebtSquasher.exe --reset-admin
```

This sets `admin` back to `admin` and forces a change on next sign-in. **Your
plan is not affected.**

### "Too many attempts. Try again in five minutes."

Login rate limiting after repeated failures. Wait five minutes.

### Another device on the network cannot connect

1. Check they are on the same network — not a guest Wi-Fi, and not cellular.
2. Use the private-network address the console prints, not `127.0.0.1`, which
   only means "this machine".
3. Allow the app through the firewall on **Private networks**.
4. Some routers have client isolation enabled, which blocks devices from talking
   to each other. Check your router settings.

---

## Numbers that look wrong

### "These payments never clear the debt"

Not a bug. Your total monthly payment is not larger than the interest being
charged, so the balance grows.

Check for a typo first — an APR entered as `2299` instead of `22.99` will do
this. If the figures are right, see
[When a calculator is not the answer](Understanding-Your-Debt#when-a-calculator-is-not-the-answer).

### "X's minimum does not cover its interest"

That account's balance grows while the plan focuses elsewhere. The schedule
accounts for it correctly. It usually means either a very high rate, or a
minimum that has not been updated in a while.

### The forecast does not match my statement

Expected, and the reasons are listed in
[The Payoff Schedule](The-Payoff-Schedule#why-your-statement-will-not-match-exactly).
The short version: the app holds minimums fixed and compounds monthly, while
issuers shrink minimums and usually compound daily.

Use the app to decide *what to do*, and your statement to reconcile to the cent.

### My percent paid off looks wrong

It compares current balance against the **starting balance** field, not against
anything historical. If you set starting balance equal to current balance, it
reads 0%. Edit the account and set the starting balance to what you originally
owed.

### The payoff order looks wrong under avalanche

Attack order and payoff order genuinely differ under avalanche. A small low-rate
card can finish on its own minimum before the big high-rate card you have been
attacking. The timeline says so where it happens. See
[Snowball vs Avalanche](Snowball-vs-Avalanche#what-the-app-does-about-the-awkward-case).

### Two people show the same "all cards clear" month

Correct when the final snowball payment wipes out the last accounts together.

---

## Data

### My data disappeared

**Browser version:** it lives in `localStorage` for the exact origin you loaded.
It will not be there if you cleared site data, used a private window, switched
browsers, or opened the app from a different address (`localhost` and
`127.0.0.1` are different origins).

**Desktop:** check the data directory still exists. If the store was corrupted,
the app moves it aside as `debt-squasher-data.json.corrupt-<timestamp>` and
starts fresh — that file may be recoverable in a text editor.

### How do I move my plan to another computer

On the old machine: **Data → Save current plan**, which writes
`DebtSquasherData.dat` next to the executable.

Copy that file next to the executable on the new machine, then **Data → Load
saved plan**.

Remember it contains your balances — move it on a USB stick or an encrypted
channel, not by email.

### How do I start over

**Data → Reset to blank** removes every account and sets the extra to $0. Save a
backup first if there is any chance you want the numbers back.

---

## Updates

### "No releases have been published yet"

The check reached GitHub but found no published release. If you are running from
source this is normal.

### "GitHub is rate limiting this address"

GitHub limits unauthenticated API requests per IP. Wait a while, or check the
[releases page](https://github.com/criso2hd-alt/debt-snowball/releases)
directly.

### "Could not reach GitHub"

No internet, or a firewall or DNS blocker is in the way. The rest of the app
works entirely offline — this only affects the update check.

### Will updating delete my data?

No. Your plan is stored outside the executable and is untouched by replacing it.
Take a backup anyway if it matters to you.

---

## Still stuck

[Open an issue](https://github.com/criso2hd-alt/debt-snowball/issues) with:

- What you did, what you expected, what happened.
- Your OS and how you are running it (desktop build or from source).
- The version from **Settings**.
- Anything printed in the console window.

**Do not attach your `.dat` file or screenshots showing real balances.** If the
problem is numeric, reproduce it with invented figures — that is more useful
anyway, because it can be turned into a test.
