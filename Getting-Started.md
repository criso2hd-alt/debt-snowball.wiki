# Getting Started

## 1. Install

### In your browser — nothing to install

**[criso2hd-alt.github.io/debt-snowball](https://criso2hd-alt.github.io/debt-snowball/)**

Open it and start. Works on Windows, Mac, Linux, Android and iPhone. No
download, no sign-up, no account, and no login screen — skip straight to
[step 3](#3-gather-your-numbers).

Your plan is saved in that browser's local storage on that device. That means:

- It never leaves your machine.
- It does **not** sync to your other devices.
- Clearing your browsing data, or using a private window, will erase it.

If you want your plan on more than one device, or a backup file you control,
use the desktop app.

### Desktop app

Download from the
[latest release](https://github.com/criso2hd-alt/debt-snowball/releases/latest):

| File | For |
|---|---|
| `DebtSquasher.exe` | Windows |
| `DebtSquasher-macOS-arm64.tar.gz` | Mac, Apple Silicon (M1 and later) |
| `DebtSquasher-macOS-x64.tar.gz` | Mac, Intel |

**Windows.** Double-click the `.exe`. SmartScreen will warn you that the
publisher is unknown, because the build is not code-signed — click *More info*
then *Run anyway*. If Windows Firewall asks, allow it on **Private networks
only**. A console window opens and your browser opens to the dashboard.

**macOS.** Extract the archive, open Terminal in that folder, and run
`./Start\ Debt\ Squasher.command`. See
[MAC_EXECUTABLE.md](https://github.com/criso2hd-alt/debt-snowball/blob/main/MAC_EXECUTABLE.md)
for the Gatekeeper steps.

### From source

```bash
git clone https://github.com/criso2hd-alt/debt-snowball.git
cd debt-snowball
npm ci
npm run dev
```

Then open the URL it prints. Needs Node.js 22.13 or newer.

---

## 2. First sign-in (desktop only)

The desktop builds run a password-protected server so that other people on your
home network cannot simply open your finances.

```
Username: admin
Password: admin
```

**You are required to change this immediately.** The starter password only works
for the first sign-in and the dashboard will not show any figures until it is
replaced with something at least eight characters long.

The browser-only version has no login, because it never leaves your browser.

---

## 3. Gather your numbers

Get your most recent statement for each card. You need four things per card, all
of which are on the statement:

| Field | Where to find it | Notes |
|---|---|---|
| **Current balance** | "Statement balance" or "New balance" | Use the statement balance, not the "available credit" figure |
| **APR** | Usually in the interest-charges box | Use the **purchase** APR. If you have promotional rates, see below |
| **Minimum payment** | "Minimum payment due" | Held fixed for the whole forecast |
| **Due day** | "Payment due date" | Just the day of the month, e.g. `17` |

There is also an optional **starting balance**, which is only used to show a
"percent paid off" figure. If you do not know or care, set it equal to the
current balance and ignore it.

And an optional **cardholder** — see
[Households and Cardholders](Households-and-Cardholders).

### Promotional and 0% rates

The app uses one fixed APR per account for the whole projection. If a card has a
0% promotional rate that expires, you have two reasonable options:

- Enter the **post-promotional** APR. The forecast will be pessimistic while the
  promo lasts, but it will not surprise you later.
- Enter `0` and set yourself a reminder for the expiry date, then update it.

Entering `0` and forgetting is how people get caught out when the rate jumps.

---

## 4. Add your accounts

Click **Add account** (or **Add your first account** on an empty dashboard),
fill in the fields, and save. Repeat for every card, store card, and any other
fixed-rate revolving debt.

You can give each card a colour and a one-character symbol so it is
recognisable at a glance in the charts and lists.

---

## 5. Set your monthly extra

This is the single most important number in the app: **how much can you pay
above the total of all your minimums each month?**

Open the simulator (**Try paying more** or **Change monthly amount**), drag the
slider, and watch the debt-free date and total interest move. When you find an
amount you can genuinely sustain, add it to your plan.

Be realistic rather than aspirational. A plan built on $300 a month that you
actually pay beats a plan built on $600 that collapses in month three and takes
your morale with it.

Zero is a legitimate answer. The app still schedules the roll-forward of freed
minimums, which alone is dramatically better than paying each card its minimum
forever.

---

## 6. Set up your monthly routine

That is the setup done. From here the ongoing work is about five minutes a
month.

1. Wait until all your statements have closed.
2. Open the app and click **Update balances**.
3. Type in the new statement balance for each card.
4. Save. Every forecast recalculates.
5. Look at **This month** on the Overview and pay those amounts.

A good trigger is two days after your last statement closes: late enough that
the numbers are final, early enough to plan the month.

---

## What next

- **[The Screens](The-Screens)** — what every part of the interface does
- **[Snowball vs Avalanche](Snowball-vs-Avalanche)** — choosing your order
- **[Understanding Your Debt](Understanding-Your-Debt)** — why any of this works
