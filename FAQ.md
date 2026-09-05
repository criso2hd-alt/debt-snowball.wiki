# FAQ

## Is it free?

Yes, entirely. No ads, no subscription, no paid tier, no upsell, no data
collection. If it helped you, [buy me a coffee](https://buymeacoffee.com/criso2hdj).

## Does it connect to my bank?

No. You type your balances in by hand, once a month. That is a deliberate
design choice: it means there are no banking credentials to store and nothing to
breach. See [Privacy and Your Data](Privacy-and-Your-Data).

## Do I need Windows?

No. There is a **[browser version](https://criso2hd-alt.github.io/debt-snowball/)**
that runs on anything with a browser — Mac, Linux, Chromebook, Android, iPhone.
Nothing to install.

The desktop builds add a shared plan across your home network and a backup
file. The browser version keeps everything in that one browser.

## Does it need internet?

No. It works completely offline. The only network request it can ever make is
the manual update check.

## Is my data sent anywhere?

No. See [Privacy and Your Data](Privacy-and-Your-Data), which also explains how
to verify this yourself rather than taking my word for it.

## Do I have to enter my card numbers?

No. There is no field for one. The app only needs balance, APR, minimum payment
and due day.

---

## Which is better, snowball or avalanche?

Avalanche costs less interest. Snowball is finished more often. The app tells
you your specific difference so you can decide with a real number rather than a
principle. See [Snowball vs Avalanche](Snowball-vs-Avalanche).

## Can I set my own payoff order?

Not currently — snowball and avalanche only. Assigning cardholders does not
change the order.

## Can I track loans, not just credit cards?

Yes, as long as the terms are roughly fixed-rate and revolving-ish: store cards,
personal loans, medical payment plans, buy-now-pay-later balances.

It fits less well for anything with a fixed amortization schedule of its own,
like a mortgage or most car loans, because the app assumes a flat minimum and
that interest is charged on the whole balance monthly. You can enter them to see
household totals, but the payoff maths for those will be approximate.

## What about 0% promotional rates?

Enter either the promotional rate or the rate it reverts to. Entering `0` and
forgetting the expiry is how people get caught out. See
[Getting Started](Getting-Started#promotional-and-0-rates).

## Why does the forecast not match my statement exactly?

Because the app holds minimums fixed and compounds monthly, while issuers shrink
minimums as balances fall and usually compound daily. Details in
[The Payoff Schedule](The-Payoff-Schedule#why-your-statement-will-not-match-exactly).

## How often should I update my balances?

Once a month, after your statements close. More often achieves nothing — the
numbers only move twelve times a year.

---

## Can my partner and I both use it?

Yes. Use the desktop build: it runs a password-protected server that other
devices on your home network can reach, and everyone shares one plan. You can
assign each card to a person and split the reporting. See
[Households and Cardholders](Households-and-Cardholders).

## Can we keep separate plans?

Run two copies with different data directories:

```
DebtSquasher.exe --data-dir=C:\Users\you\PlanA --port=8787
DebtSquasher.exe --data-dir=C:\Users\you\PlanB --port=8788
```

## Is the LAN server safe to expose to the internet?

**No.** It is plain HTTP and built for a home network behind a router. Do not
port forward it.

---

## Why does the app close when I close my browser?

Because leaving a server running invisibly after you think you have quit is bad
behaviour. It stops about 15 seconds after the last window closes — long enough
to survive a page reload. Use `--keep-running` if you want it always on.

## Does it update itself?

No, and deliberately not. It checks for updates when you ask, and links you to
the download. Silently replacing an unsigned binary with no signature
verification would be a worse trade than the convenience is worth. Your data
survives an update untouched.

## Why is the app unsigned?

Code signing certificates cost money annually. This is a free app with no
revenue. The source is public and builds in one command if you would rather not
trust a binary.

---

## Can I contribute?

Yes — [issues](https://github.com/criso2hd-alt/debt-snowball/issues) and pull
requests are welcome. Bug reports with reproducible numbers are especially
useful, because they turn straight into tests.

Please do not include real balances in an issue. Invented figures that
reproduce the problem are better anyway.

## What licence is it under?

[MIT](https://github.com/criso2hd-alt/debt-snowball/blob/main/LICENSE). Use it,
modify it, fork it, redistribute it, build something commercial on it — all
fine. The only condition is that you keep the copyright notice.

It also comes with no warranty, which for a tool that does financial arithmetic
is worth reading literally: check the numbers before you act on them.

## Is this financial advice?

No. It is a calculator that does arithmetic on numbers you supply. It does not
know your income or circumstances and has no opinion about what you should do.
For actual advice, and especially if the plan does not close, talk to a
non-profit credit counsellor — see
[Understanding Your Debt](Understanding-Your-Debt#when-a-calculator-is-not-the-answer).
