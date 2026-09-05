# The Screens

Every screen reads from the same single payoff schedule, so no two numbers
anywhere in the app can disagree with each other.

---

## Overview

![Overview](https://raw.githubusercontent.com/criso2hd-alt/debt-snowball/main/docs/screenshots/01-overview.png)

The daily driver. It answers *"what do I pay right now"* before anything else.

### What you owe today

Total balance across every account, a ring showing what percentage of your
original debt is gone, and three facts:

- **Debt-free** — the calendar month of your final payment.
- **Interest still ahead** — everything you will pay in interest from today
  until the end, on the current plan. This is the number that shrinks fastest
  when you increase your monthly amount.
- **You pay each month** — all minimums plus your extra.

### This month

The checklist. Each account with:

- Its **real next due date** (correctly clamped — a 31st due day lands on the
  28th in February rather than skipping a month).
- The **exact amount** to pay.
- Whether that is just the minimum, or `minimum + snowball` when it is the
  current target.
- A **Clears it** flag when this payment kills the account.

Underneath: how much of this month's total is interest versus principal. That
one line is the most sobering thing in the app and the reason it is on the
front page.

### What if

A slider. Drag it and everything reprices live: how much sooner you finish, how
much interest you save, and the new debt-free date. Use it to find an amount you
can actually commit to.

### Balance over time

Three lines on a shared timeline. See [The Chart](#the-chart) below.

### Your accounts

A card per account with balance, APR, percent paid off, minimum, next due date
and the month it disappears. The current target is badged **PAYING NOW**.

---

## Accounts

![Accounts](https://raw.githubusercontent.com/criso2hd-alt/debt-snowball/main/docs/screenshots/02-accounts.png)

The full list, one row each, showing what the card costs you **in interest this
month** — a number no statement puts in front of you — and the month it is
scheduled to disappear.

Click the `•••` on any row to edit or delete it. **Update balances** opens the
monthly check-in where you type the new statement balance for every card at
once.

---

## Payoff Plan

![Payoff Plan](https://raw.githubusercontent.com/criso2hd-alt/debt-snowball/main/docs/screenshots/03-payoff-plan.png)

The order you kill them in, and what happens at each step.

At the top, the **strategy switch** with a plain-English comparison of what the
other order would cost or save. See
[Snowball vs Avalanche](Snowball-vs-Avalanche).

Then a numbered timeline. For each account:

- **You send this month** for the current target, or **payment once targeted**
  for later ones.
- **Gone by** — the month it clears.
- **Interest it costs** — total interest that card will cost you before it dies.
- A note explaining what its freed minimum rolls into next, and how much that
  raises the next payment.

Occasionally a small low-rate card clears *before* the account above it in the
order, just by running on its own minimum. When that happens the app says so
rather than pretending the sequence is strict.

On the right, the **finish line** panel: the date, what you send monthly broken
into minimums and extra, total interest from here, and the total you will pay.

---

## Schedule

![Schedule](https://raw.githubusercontent.com/criso2hd-alt/debt-snowball/main/docs/screenshots/04-schedule.png)

The full amortization. Every month from now until you are free.

Four summary tiles at the top: payments remaining, debt-free date, interest from
here (and what percentage of today's balance that represents), and total you
will pay.

Then the table, grouped by year with per-year subtotals. Each row is one month:

| Column | Meaning |
|---|---|
| **Month** | Calendar month and its number in the plan |
| **Payment** | Everything you send that month |
| **Interest** | What the balances cost you — money that buys you nothing |
| **Principal** | What actually came off the debt |
| **Balance left** | What remains at the end of that month |

Click any row to expand it into a per-account breakdown of that same split. The
target account is tagged. Months where an account clears are highlighted with a
star and a note.

**Download CSV** exports the whole schedule, including per-account payment and
balance columns, for a spreadsheet.

See [The Payoff Schedule](The-Payoff-Schedule) for how to read it properly.

---

## Progress

![Progress](https://raw.githubusercontent.com/criso2hd-alt/debt-snowball/main/docs/screenshots/05-progress.png)

What you have actually moved, and what your effort is buying.

- **Paid down so far** against your original balances.
- **Interest your snowball avoids** — compared with the honest baseline of
  paying every card its minimum forever and never rolling anything forward.
- **Time your snowball saves** — same comparison, in months and years.
- **Interest still ahead** and your **monthly commitment**.
- **Where the debt sits** — each account's share of the total.

Toggle **By cardholder** for the household split — see
[Households and Cardholders](Households-and-Cardholders).

![By cardholder](https://raw.githubusercontent.com/criso2hd-alt/debt-snowball/main/docs/screenshots/06-progress-by-cardholder.png)

---

## Reminders

![Reminders](https://raw.githubusercontent.com/criso2hd-alt/debt-snowball/main/docs/screenshots/07-reminders.png)

Every account sorted by which is due soonest, with the real date, days
remaining, and the minimum owed.

**The switches are a display preference on this device only. Nothing is emailed
or texted.** The app has no server to send from and no address for you. Use your
phone's calendar or your bank's own alerts for actual notifications.

The header also shows a **due within 7 days** chip when payments are close.

---

## Settings

![Settings](https://raw.githubusercontent.com/criso2hd-alt/debt-snowball/main/docs/screenshots/08-settings.png)

- **Storage** — local-only, or private-network for the desktop build.
- **Payoff strategy** — snowball or avalanche.
- **Extra each month** — opens the simulator.
- **Rounding** — how interest is calculated.
- **Version and updates** — see below.
- **Why there is no bank sync.**

---

## The chart

The balance-over-time chart appears on the Overview and on Progress. It plots up
to three futures on one shared timeline:

| Line | Meaning |
|---|---|
| **Minimums only** (dotted grey) | If you paid every card its minimum forever and never rolled anything forward. The honest "change nothing" baseline. |
| **Your plan** (solid green) | What actually happens if you follow the current plan. |
| **Plus extra** (dashed clay) | The what-if amount from the slider. |

The gap between the grey line and the green line is what your snowball is worth,
in time and in money. For most people it is startlingly wide.

Numbered markers sit on the green line at the month each account disappears,
listed underneath with names and dates. Hovering anywhere gives a readout of all
three lines at that month.

---

## Checking for updates

**Settings → Check for updates** compares your version against the latest GitHub
release.

It is **manual on purpose**. The app makes no other network requests at all, and
a silent background poll would quietly tell GitHub your IP address and the fact
that you still run a debt tracker. Pressing the button sends one request for a
version number and transmits nothing about your plan.

Updating is a manual download-and-replace. The app deliberately does not
overwrite its own binary: on Windows the running executable is locked, the
builds are unsigned, and nothing verifies what was downloaded — so silently
replacing them would be a bad trade for the convenience.

**Your data is stored separately from the application and survives an update
untouched.**
