# Runpod Minimum Payment: How Little Can You Deposit, What Happens at $0, and Can You Get a Refund?

Runpod's minimum payment is **$10** if you pay by credit or debit card. That's the official floor for a first deposit, and the docs explicitly suggest it for anyone evaluating the platform. There are two other numbers that matter just as much: prepaid cards should deposit **at least $100 per transaction** (a Stripe fraud rule, not a Runpod rule), and cryptocurrency has **no published minimum** at all. One caveat before you send anything: Runpod credits are non-refundable and cannot be withdrawn once deposited.

Runpod is a GPU cloud for training and inference, and it works differently from most cloud providers you may have used. There is no plan, no subscription, no monthly fee. You buy credits, and compute and storage are billed per second against that balance, with no data transfer fees. So "minimum payment" really means two things here: the minimum deposit, and the minimum balance needed to actually run something.

> **Quick answer:** credit or debit card minimum deposit is **$10** (Visa, Mastercard, Amex and other Stripe-supported cards). Prepaid cards: **$100+ per transaction**. Crypto: no published minimum. Credits are **non-refundable**. 👉 [Top up a Runpod account starting at $10](https://runpod.io?ref=9vs4cwnv)

## Payment methods and their minimums

Since Runpod has no fixed plans to compare, the equivalent table is how you can fund an account. Prices and payment availability are always worth re-checking on the checkout page, since processors change their rules without much notice.

| Method | Processed by | Minimum | Auto-pay | Notes |
| --- | --- | --- | --- | --- |
| Credit / debit card | Stripe | $10 per deposit; prepaid cards $100+ advised | Yes | Visa, Mastercard, Amex, other Stripe-supported cards |
| Cryptocurrency | Integrated payment processors | Not published | No | Complete the processor's KYC before your first payment; supported coins and networks are shown at checkout, not in the docs |
| Business invoicing | Runpod sales | Transactions over $5,000 | No | ACH, wire transfer, or credit card; set up through sales |

The practical trade-off is simple. Small deposits by card work fine for testing. But if you want hands-off refills, only a saved card supports auto-pay; a crypto wallet alone means manually watching your balance and topping up yourself.

## The minimum balance to deploy a Pod

To deploy a new Pod, your account must hold **at least one hour's worth of credits for the configuration you selected**. If your balance is below that, Runpod won't start the Pod; you either deposit more or pick a cheaper GPU.

How much that is depends entirely on the card class and cloud tier you choose, and rates change, so check the current GPU prices in the console before you size your first deposit. Budget cards cost well under a dollar per hour, which is why the $10 minimum covers a decent first test session on a small configuration.

## Auto-pay has a hidden condition: a $100 active balance

Auto-pay lives on the billing page. You set a threshold (the balance that triggers it) and an amount (what gets charged), and Runpod bills your default saved card when the balance drops near that threshold. To prevent duplicate charges, auto-pay attempts are limited to **once per hour**.

Here's the part the billing docs don't spell out but Runpod's own funding guide does: auto-pay only replenishes your balance **if you currently have at least $100 in active balance**. If your balance drops below $100, auto-pay doesn't fire. That changes how you should use it. A $10 test deposit won't backstop itself; auto-pay is a tool for accounts that keep a real balance, not a safety net for near-empty ones.

Two more failure modes worth knowing. Auto-pay only charges a saved card, so crypto users can't use it. And if the card charge itself fails (insufficient funds on the card, for example), the charge bounces while your Runpod balance keeps draining, and your Pods stop anyway.

👉 [Add a card and turn on auto-pay from the Runpod site](https://runpod.io?ref=9vs4cwnv)

## What happens when your balance hits $0

Billing runs every 5 minutes and deducts in real time. When your balance reaches $0, Runpod automatically stops all running Pods. What happens next depends on one thing: whether the Pod has a network volume attached.

- **With a network volume:** the Pod stops and your data stays on the volume.
- **Without one:** the Pod is terminated and the data cannot be recovered.

Meanwhile, storage charges keep accruing even at a $0 balance. If those charges go uncovered for long enough, the network volume itself can be terminated, and its data is gone too. Runpod's docs are blunt about this: the platform is not designed for long-term data storage, and critical data should be backed up externally on a regular schedule.

This is also why a stopped Pod isn't free. Container disk stops billing when the Pod stops, but a volume disk on a stopped Pod bills at **$0.20/GB/month**, double the running rate, and network volumes keep billing at their normal rate. If you're done with a Pod for good, terminating it beats leaving it stopped with data you no longer need.

The cheapest insurance is a low balance notification, which is off by default. Go to Settings, open General notifications, enable it, and set a dollar threshold. While your balance is below that number, Runpod emails you once a day. A reasonable threshold covers a few days of your typical spend, so a weekend or holiday doesn't run your account dry.

## Refunds: there aren't any

Runpod credits are non-refundable and cannot be withdrawn, for card and crypto deposits alike. Once the money is in, it can only be spent on Runpod services. That makes the minimum payment question more consequential than it looks on other platforms: a deposit is a one-way commitment.

The docs' own advice is to start with $10 and, if you're unsure about committing to a larger deposit, ask questions in the Runpod Discord community first. That's a sensible order of operations given the no-refund policy.

👉 [Make a $10 first deposit and test the platform](https://runpod.io?ref=9vs4cwnv)

## Card declines: three traps to avoid

Card payments through Stripe fail more often than you'd expect, and the error message rarely tells you why. Three patterns cause most of the trouble:

1. **Small prepaid top-ups.** Small deposits, especially shortly after a large one, trip Stripe's fraud detection. If you use a prepaid card, deposit at least $100 per transaction instead of splitting it into several smaller ones.
2. **Retrying with different cards.** When a card is declined, the reflex is to try another one. That can trigger a temporary block on all payments for your account, even transactions that would otherwise have gone through. These blocks usually clear within 24 hours, sooner if you contact support. The correct first move is calling your bank, not cycling cards.
3. **Mismatched card details.** A card number, expiry, CVV or billing address that doesn't match the issuer's records gets declined, and tiny discrepancies are enough. First-time, large, and international charges face fraud checks more often; a 3D Secure prompt is normal, so just complete it.

## The $80/hour spend limit

New accounts have a default spending limit of **$80 per hour across all resources**, which protects you from misconfigured workloads or runaway processes eating your balance. The limit rises automatically as your account history builds. If you need a higher one right away, contacting support with your use case works.

There's also a faster route through paid usage tiers, per the official docs: the $250 tier raises the limit to at least $100/hour and the $750 tier to $200/hour. A paid tier is a monthly prepayment that comes back to you in full as credit, so it's pre-commitment rather than an extra cost, but it's still money locked in before your limit moves.

## Storage rates, briefly

Storage is what drains a balance while nothing is running, so it belongs in any deposit calculation:

- Container disk (running Pods): $0.10/GB/month
- Volume disk (running Pods): $0.10/GB/month
- Volume disk (stopped Pods): $0.20/GB/month
- Network volumes: $0.07/GB/month under 1TB, $0.05/GB/month over
- Global volumes: first 100GB per account free, then $0.09/GB/month, with read/write requests billed separately

You're not charged for storage when the host machine is unavailable.

One more tip from Runpod's own blog, useful if you tend to forget running Pods overnight: put a timeout in the Pod's Docker Command field, like `bash -c "nohup sleep 2h; runpodctl stop pod $RUNPOD_POD_ID" &`, and the Pod stops itself after the interval you set. 👉 [Runpod's funding guide covers this and other balance-saving setups](https://www.runpod.io/blog/manage-runpod-account-funding?ref=9vs4cwnv)

## FAQ

**What is the minimum payment on Runpod?** $10 by credit or debit card. Prepaid cards should deposit $100 or more per transaction, and crypto minimums aren't published.

**Can I pay with crypto, and is there a minimum?** Yes, through integrated payment processors after completing their KYC check. No minimum deposit has been published; supported coins, networks, and any fees are set by the processor's checkout page.

**What's the cheapest Pod I can deploy?** One that costs less than your balance, since you need at least one hour's worth of credits for your chosen configuration. Pick a low-end GPU and check its current hourly rate in the console.

**Can I get a refund on my credits?** No. Credits are non-refundable and can't be withdrawn once deposited.

**Does my data survive if my balance hits $0?** Only if the Pod has a network volume attached. Without one, the Pod is terminated and its data can't be recovered. Even network volume data is eventually lost if storage charges stay unpaid at a $0 balance.

## Which minimum fits your situation

- **Occasional short jobs:** a $10 card deposit is enough. Per-second billing means you only pay for what runs, and you can add more when a project justifies it.
- **Long training runs or serverless endpoints you can't babysit:** use a saved card with auto-pay, keep your active balance at or above $100 so auto-pay actually works, and keep the card funded above your refill amount. Turn on low balance notifications as a second layer.
- **Spending over $5,000:** contact Runpod's sales team to set up business invoicing with ACH, wire, or card.

Before you deposit anything, two things to confirm: the GPU rate for your planned configuration in the console, and the reminder that every dollar you add stays there. 👉 [Create a Runpod account and make your first deposit](https://runpod.io?ref=9vs4cwnv)
