# How the Maths Works

The whole engine is one file:
[`app/lib/plan.ts`](https://github.com/criso2hd-alt/debt-snowball/blob/main/app/lib/plan.ts).
It is readable, commented, and covered by tests.

---

## One schedule, read many ways

The app builds **one** complete month-by-month schedule and every figure in the
interface is read back out of it.

This sounds like an implementation detail. It is not — it is the reason the
headline numbers and the schedule table can never disagree. An earlier version
estimated the summary figures separately from the table, and they drifted apart.
Now the "debt-free" date on the Overview and the last row of the Schedule are
the same computation.

---

## What happens each month

For each month, in this exact order:

**1. Interest posts** on the balance carried into the month:

```
interest = round(balance × APR ÷ 1200)
```

`APR ÷ 1200` is the monthly rate — the annual percentage divided by 12, and by
100 to convert from a percentage. Rounded to the nearest cent.

**2. Every account receives its minimum**, in attack order, capped at what it
actually owes and at the remaining budget.

**3. Everything left attacks the target.** Whatever remains goes to the first
unpaid account in the attack order. If that clears it with money to spare, the
remainder spills to the next account **in the same month** — no payment is
wasted.

The monthly budget is fixed at the start:

```
budget = sum of all minimums + your extra
```

It does not shrink when an account clears. That is the snowball: the freed
minimum stays in the budget and rolls onto the next target.

---

## Attack order

Fixed once at the start of the plan, not re-sorted every month.

```
snowball:   smallest balance first, ties broken by higher APR
avalanche:  highest APR first, ties broken by smaller balance
```

**Why fixed matters.** An earlier version re-sorted by current balance each
month, which meant the target could silently swap mid-payoff — you would be
attacking one card, and a month later the plan had moved to another with neither
of them finished. Locking the order at the start is both correct and what people
actually do.

---

## Arithmetic in whole cents

All internal arithmetic runs in integer cents, converted to dollars only for
display.

Floating-point dollars accumulate error over hundreds of monthly roundings. A
plan running 30 years is 360 rounding operations per account. Cents make the
books balance exactly, which the tests assert:

```
total paid  ==  starting balance  +  total interest
```

to within a cent.

---

## Plans that never finish

If your payments cannot outpace your interest, the balance grows every month
forever.

The engine detects this directly: if a month ends with a **higher** balance than
it started with, the payments cannot win — the budget is fixed and the balance
is now larger, so every subsequent month is worse. It stops there and reports
`complete: false` rather than running to a 600-month cap and printing a date 50
years out.

It also flags individual accounts whose minimum does not cover their own monthly
interest, with the exact shortfall.

Lifetime totals are suppressed for a plan that never closes — showing "interest
ahead" from a two-month partial simulation would badly understate the situation,
so the app says **Unbounded** instead.

---

## The comparison baselines

Three plans are computed:

| Plan | How | Used for |
|---|---|---|
| **Your plan** | Your strategy, your extra, minimums roll forward | Everything |
| **Minimums only** | No extra, and freed minimums **do not** roll forward | The "change nothing" baseline |
| **Faster** | Your extra plus the slider amount | The what-if |

The minimums-only baseline is deliberately the honest one: when an account
clears, its minimum leaves the budget entirely, which is what happens if you are
not consciously rolling it forward. The difference between that and your plan is
what your effort is actually worth.

---

## Due dates

Real calendar dates, clamped to months that are too short:

- A due day of 31 lands on **28 February** (or 29 in a leap year), not 3 March.
- If this month's date has passed, the next occurrence is used.

An earlier version used JavaScript's default date rollover, which silently
turned "the 31st" into the 3rd of the following month.

---

## Per-cardholder figures

Read out of the same shared schedule, summed per owner. Not simulated
separately — see
[Households and Cardholders](Households-and-Cardholders#the-important-caveat).

---

## What is not modelled

Be aware of these when comparing against a statement:

| Not modelled | Effect on the forecast |
|---|---|
| **Shrinking minimums** | Forecast is slightly conservative on time |
| **Daily compounding** | Forecast shows slightly less interest than reality |
| **Statement cycles** | The app works in whole calendar months |
| **New purchases** | Assumes none |
| **Fees** | Annual, late and over-limit fees are ignored |
| **Promotional rate expiry** | One fixed APR per account for the whole plan |
| **Variable rates** | APRs are treated as fixed |

---

## The tests

`npm run test:plan` runs the engine suite. Among other things it checks:

- A single debt matches the **closed-form amortization formula**
  `n = −ln(1 − rP/A) / ln(1+r)`.
- Total paid equals starting balance plus interest, to the cent.
- Every month's rows reconcile with the running balance.
- Avalanche never costs more interest than snowball on the same budget.
- Rolling freed minimums beats leaving them behind.
- An under-funded plan is reported, not silently capped.
- An interest-free debt pays down at exactly the payment rate.
- Due dates clamp correctly in short months.
- Owner totals reconcile with the household total.

If you find a case where the arithmetic is wrong, please
[open an issue](https://github.com/criso2hd-alt/debt-snowball/issues) — a
reproducible set of inputs is enough.
