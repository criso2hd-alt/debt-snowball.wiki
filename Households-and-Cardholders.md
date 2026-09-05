# Households and Cardholders

![By cardholder](https://raw.githubusercontent.com/criso2hd-alt/debt-snowball/main/docs/screenshots/06-progress-by-cardholder.png)

Most debt plans belong to more than one person. Two partners, several cards
each, one bank account paying all of it.

Assign a **cardholder** to each account and every total can be split per person
as well as viewed as one household figure.

---

## Assigning cardholders

Edit any account and fill in the **Cardholder** field. It offers the names you
have already used, so the second card for the same person is one click.

The field is optional. Accounts without one are grouped as **Unassigned**, which
sorts last.

Use whatever names make sense to you — first names, nicknames, "mine" and
"hers". It is a label, and it is stored only on your own machine.

---

## Reading the breakdown

**Progress → By cardholder** gives a card per person showing:

| Figure | Meaning |
|---|---|
| **Cards** | How many accounts they hold |
| **Balance** | Total currently owed on their cards |
| **Share** | Percentage of the household's total debt |
| **Paid off** | Progress against their original balances |
| **Minimums** | Their combined required minimum payments |
| **Interest ahead** | What their cards will cost in interest under the current plan |
| **All cards clear** | The month their last account disappears |

Underneath, a split bar showing each person's share of the whole.

---

## The important caveat

**A household runs one snowball across everybody's cards.** These figures come
from that single shared schedule — they are not the result of simulating each
person paying alone.

This matters for interpreting **interest ahead**. Whoever holds the currently
targeted card sees their interest fall fastest. That is not because they are
managing money better. It is because the household's extra payment is pointed at
their card this month.

If you simulated each person separately you would get a different, larger number
for both — and it would describe a plan nobody is following.

Similarly, **All cards clear** can land on the same month for both people, when
the final snowball payment wipes out the last accounts together.

---

## Does ownership change the payoff order?

**No.** Cardholder assignment is descriptive. It labels and reports; the payoff
order is still decided purely by
[snowball or avalanche](Snowball-vs-Avalanche).

Prioritising by person — "clear mine first" — almost always costs more interest
than either strategy, because it ignores both balance and rate. If you want to
do it anyway, the practical approach is to pay that card manually outside the
plan.

---

## Using it well

### It is a conversation tool, not a scoreboard

The most useful thing about the split is that it makes an uncomfortable
conversation concrete. "We owe a lot" is a fight. "We owe $13,020, here is the
split, here is the date it ends" is a plan.

Be careful with the share percentage. It shows who *holds* the debt, not who
*caused* it, and those are frequently different things. A card in one person's
name is often paying for shared groceries, a shared car repair, or a family
emergency. Whose name is on the account is usually an accident of who could get
approved.

### It is genuinely useful for

- Seeing whether one person's high-rate card is dominating the household's
  interest bill.
- Understanding why one person's balances seem stuck — usually because the
  snowball is pointed elsewhere.
- Keeping track when cards are managed separately but paid jointly.
- Splitting reporting for tax, business, or separation purposes.

### It is not useful for

- Deciding who "should" pay what. The app has no view on that.
- Assigning blame. It is arithmetic, not a ledger of fault.

---

## Privacy

Cardholder names are stored exactly like everything else: in your browser's
local storage, or in the desktop app's local data file. They are never
transmitted anywhere.

On the desktop build, everyone who signs in shares **one plan** — so both
partners see all accounts and both names. There is no per-user privacy within a
household install. If you need genuinely separate plans, run two copies with
different data directories:

```
DebtSquasher.exe --data-dir=C:\Users\you\DebtSquasherA
```
