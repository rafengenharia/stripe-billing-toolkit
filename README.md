# Stripe Billing Toolkit for .NET

The billing layer of a .NET SaaS on Stripe: the part that has to stay correct after the first week.

Most Stripe samples stop at checkout. Production breaks one step later: webhooks arrive twice, out of order, or retry after a failure, and naive handlers corrupt subscription state.

This repository is the product page for the toolkit. The source code is distributed as a commercial package. The free, runnable sample lives in [stripe-webhook-idempotent-dotnet](https://github.com/rafengenharia/stripe-webhook-idempotent-dotnet).

## What it covers

- **Idempotent webhook processing.** Signature verified before the payload is read, deduplicated by event id, safe to retry, and correct when two deliveries for the same subscription arrive at the same time. Each handler re-reads the subscription from Stripe before writing, so an out-of-order event reconciles instead of corrupting state.
- **Subscription lifecycle.** Cancel at period end, cancel now, pause and resume collection, plan change with a proration preview before you commit, past-due grace period with a configurable expiry action, and a recovery reminder ladder that stops when payment lands.
- **Catalog.** Plans, versions and prices per currency in configuration: flat, per seat, tiered, volume and hybrid, with trial, setup fee and allowed coupons.
- **Usage.** Metered reporting to Stripe with an idempotency key on every report.
- **Read models.** Invoices, credit notes and balance read live from Stripe, with no local copy to drift.
- **Outbound webhooks.** Signed, with exponential retry and an idempotent outbox.
- **Operations.** Health and readiness endpoints, OpenTelemetry traces and metrics, MRR/ARR/churn/LTV derived live from Stripe, and privacy commands to export and erase a subject's data.

## The proof

1,314 tests: 1,301 pass offline, and 13 drive the real Stripe API surface through stripe-mock when you run it in Docker. Webhook idempotency, retries, out-of-order delivery and concurrent delivery each have their own tests.

## What it is not

- **Not a SaaS starter.** No login, no UI, no multi-tenancy. One deployment serves one billing account.
- **SQLite only.** Another database is a port, not a configuration switch.
- **No Pix or boleto.** The Brazilian payment-method layer is not proven end to end and is not supported.
- **Not a hosted service.** You get the source, not an account on someone else's server.

## Stack

.NET 10, ASP.NET Core, vertical slices, EF Core, Stripe.net, xUnit. No MediatR, no AutoMapper, no commercial dependency for buyers.

## Try it before you read further

The free sample runs the replay test in about two minutes, with no Stripe account: [stripe-webhook-idempotent-dotnet](https://github.com/rafengenharia/stripe-webhook-idempotent-dotnet).
