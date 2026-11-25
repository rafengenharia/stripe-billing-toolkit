# Stripe Billing Toolkit for .NET

Subscription billing with Stripe, done right in ASP.NET Core (.NET 10) — the parts most samples skip, with the test suite to prove them.

## What it is

Most Stripe integration samples stop at checkout. Production breaks one step later: webhooks arrive twice, out of order, or retry after a failure — and naive handlers corrupt subscription state. This toolkit is that missing layer:

- **Idempotent webhook processing** — dedup, retries, out-of-order delivery, signature validation
- **Plans and checkout** — free/pro tiers wired end to end
- **Proration** — plan changes without billing surprises
- **Customer portal** — cancel and reactivate flows
- **Fake billing provider** — develop locally without a Stripe account
- **30+ automated tests**, including against stripe-mock

## Stack

.NET 10 (LTS) · ASP.NET Core · vertical slices · Stripe.net SDK · xUnit · GitHub Actions CI.
No MediatR, no AutoMapper — zero commercial-license dependencies for buyers.

## Status

In active development. The full toolkit is a paid product; a free community tier will be published in this repository. Watch the repo to follow along.

## Roadmap

1. Idempotent Stripe webhook handler + test suite
2. Plans Free/Pro + checkout
3. Proration on plan change
4. Customer portal + cancel/reactivate
5. Fake provider for local development

## About the author

Built by **Ricardo Ferreira**, a senior software engineer from Brazil with 20+ years of experience designing and running backend systems, most of them on .NET/C#. This toolkit distills hard-earned billing lessons from real production systems — every design decision is documented, and every guarantee is covered by a test you can read and run.

Open to interesting conversations about backend engineering, billing systems, and remote work. Reach out here on GitHub.
