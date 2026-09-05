# The Payoff Schedule

![Schedule](https://raw.githubusercontent.com/criso2hd-alt/debt-snowball/main/docs/screenshots/04-schedule.png)

The Schedule screen is a full **amortization table**: every month from now until
your last payment, with each payment split into the part that costs you money
and the part that buys you freedom.

Most people have never seen their own debt laid out this way. It is worth ten
minutes.

---

## Reading a row

| Column | What it means |
|---|---|
| **Month** | The calendar month, and its number in the plan |
| **Payment** | Everything you send out that month |
| **Interest** | What your balances charged you. This buys you nothing |
| **Principal** | What actually came off what you owe |
| **Balance left** | What remains at the end of that month |

The relationship is always:

```
balance left  =  balance at the start  +  interest  −  payment
principal     =  payment  −  interest
```

Click any row to expand it into the same breakdown per account, so you can see
exactly which card ate the interest.

---

## What to look for

### 1. The interest column in month one

This is the number that changes how people think about their debt. It is the
amount you are paying purely for the privilege of owing money. Nothing about
your life improves because of it.

### 2. How the split moves over time

Scroll from the first year to the last. Early on, interest is a large slice of
every payment. By the end it is almost nothing and nearly the whole payment is
principal.

This is why **progress feels slow at first and then suddenly fast**. You are not
imagining it and you are not doing it wrong — it is the shape of the maths. The
worst part is the beginning, and it gets structurally easier every month.

### 3. The milestone rows

Months where an account clears are highlighted with a star. Those are the
moments the snowball gets bigger. Watch the payment on the *next* account jump
in the following month.

### 4. The year subtotals

Each year header shows total paid and total interest for that year. Comparing
year one against year three shows the acceleration clearly.

---

## The summary tiles

| Tile | Meaning |
|---|---|
| **Payments remaining** | How many more months, and how many years that is |
| **Debt-free** | The month of the final payment, and what you pay monthly |
| **Interest from here** | Everything you will still pay in interest, and what percentage of today's balance that represents |
| **Total you will pay** | Today's balance plus all remaining interest |

That last tile is worth sitting with. If you owe $13,020 and the total is
$16,383, then **$3,363 of your future income is already committed to interest**
unless you change something.

---

## Exporting to CSV

**Download CSV** gives you the whole schedule, plus per-account payment and
balance columns, for a spreadsheet.

Useful for keeping your own records, charting it your way, or sharing with a
credit counsellor.

**The exported file contains your real balances.** Treat it like a bank
statement — it is not something to email around or drop in a shared folder.

---

## Why your statement will not match exactly

The schedule is a planning projection. Real statements differ slightly, for
reasons worth understanding:

**Minimum payments shrink.** The app holds your minimum fixed for the whole
projection. Most issuers recalculate it as a percentage of the balance, so your
real minimum falls as you pay down. This makes the app's forecast slightly
*conservative* on time — which is the right direction for a planning tool to
err.

**Daily compounding.** The app compounds monthly at `APR / 12`. Most issuers
compound daily. Over a long plan this adds up to a small amount more interest
than shown.

**Statement timing.** Your billing cycle is not the calendar month. The app
works in whole calendar months.

**New charges.** The projection assumes you add nothing. Every new purchase
pushes the date back.

**Fees.** Annual fees, late fees and over-limit fees are not modelled.

The schedule is accurate for deciding *what to do*. Use your statement for
reconciling to the cent.

---

## When the schedule will not close

If your payments cannot outpace your interest, the app does not print a fake
date. It stops and tells you:

> **These payments never clear the debt.** The interest charged each month is at
> least as large as the total you are paying.

You will also see a per-account warning when a single card's minimum does not
cover its own interest, with the monthly shortfall.

This is real information, not a failure. It means the arithmetic does not work
at your current rates and payment level, and finding that out now is far better
than finding out in three years.

See
[When a calculator is not the answer](Understanding-Your-Debt#when-a-calculator-is-not-the-answer).
