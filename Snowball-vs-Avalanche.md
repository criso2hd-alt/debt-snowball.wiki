# Snowball vs Avalanche

Both methods do the same thing: pay every minimum, then throw everything left at
**one** account until it dies, then roll that payment into the next.

They differ only in **which account you attack first**.

| | Snowball | Avalanche |
|---|---|---|
| **Target** | Smallest balance first | Highest APR first |
| **Optimises for** | Momentum | Money |
| **First win arrives** | Soon | Possibly much later |
| **Total interest** | Slightly more | The mathematical minimum |
| **Completion rate** | Higher in practice | Lower in practice |

---

## The honest trade-off

Avalanche is mathematically optimal. Attacking the highest rate first always
costs the least interest — this is provable, not a matter of opinion.

Snowball is usually *slightly* worse on paper and better in practice, because
finishing a debt plan is a behavioural problem, not just an arithmetic one.

**The gap is usually smaller than people expect.** For a typical set of cards it
is often a few hundred dollars and a month or two over a multi-year plan. This
app tells you your actual number rather than making you guess: switch the
strategy and read the line underneath, which says something like

> *Switching to avalanche would save about $180 in interest and finish 1 month
> sooner.*

Now it is an informed decision. If the difference is $60, take the momentum. If
it is $3,000, take the money.

---

## When snowball is the right call

- You have never finished a debt plan before.
- You have one or two small balances that could be gone within a few months.
- You have tried and given up before, and need proof it works.
- The number of separate bills is itself the stressful part.

Closing an account is a real, visible event. It is one fewer due date, one fewer
login, one fewer thing in your head. That relief is worth actual money to most
people, and pretending otherwise is how optimal plans get abandoned.

## When avalanche is the right call

- You have one card at a punishing rate — a store card at 29.99%, a cash-advance
  balance — and it is quietly eating you alive.
- Your balances are all roughly similar in size, so snowball's "quick win" is not
  actually quick.
- You are confident you will stick to a plan regardless of how it feels.
- The app tells you the difference is large.

**A high-rate card that is also your largest balance is the worst case for
snowball.** You would clear several small cheap cards while the expensive one
compounds. Check the comparison line — this is exactly the situation it exists
to catch.

---

## What the app does about the awkward case

Under avalanche, the attack order and the *payoff* order can genuinely differ. A
small low-rate card sitting on its own minimum may finish before the big
high-rate card you have been attacking for two years.

The Payoff Plan timeline lists accounts in **attack order**, and where a card
clears out of turn it says so:

> *Small enough to finish on its own minimum before the account above it — no
> extra needed here.*

It also only describes a payment rolling forward when the next account really
does outlast the current one. This matters because a naive implementation shows
the wrong card as "paying now" and quotes the wrong payment amount.

---

## Can I use a custom order?

Not currently. The app supports snowball and avalanche.

If you want a specific card first for a reason the algorithm cannot know — it is
a family loan, it is threatening collections, it has a promotional rate about to
expire — the practical workaround is to pay that card manually and enter your
remaining accounts here.

Cardholder assignment is descriptive only: it labels and reports, it does not
change the payoff order. Prioritising by person usually costs more interest than
either strategy, which is why it is not offered as a one-click option.

---

## Changing your mind

Switch as often as you like. The strategy is stored with your plan and the
entire schedule recalculates instantly. Nothing is lost and no progress is
reset — the app always works from today's balances.

A common and entirely sensible pattern: start on snowball to clear two small
cards and prove to yourself the method works, then switch to avalanche for the
long grind on the big expensive one.
