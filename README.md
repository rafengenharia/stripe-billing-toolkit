# Stripe Billing Toolkit for .NET

A planned toolkit for subscription billing with Stripe in ASP.NET Core (.NET 10).

**Status: early development. This repository currently contains only this README, the license and a .gitignore. No code, tests or CI are published yet.**

## The problem

Most Stripe integration samples stop at checkout. Production breaks one step later: webhooks arrive twice, out of order, or retry after a failure, and naive handlers corrupt subscription state. The goal of this toolkit is to cover that missing layer.

## Planned scope

Nothing below is available yet. This is the plan, in order:

1. Idempotent Stripe webhook handler: dedup, retries, out-of-order delivery, signature validation, with an automated test suite
2. Plans (Free and Pro) and checkout
3. Proration on plan change
4. Customer portal with cancel and reactivate flows
5. Fake billing provider for local development without a Stripe account

## Intended stack

.NET 10 (LTS), ASP.NET Core, vertical slices, the official Stripe.net SDK, xUnit, GitHub Actions. The aim is zero commercial-license dependencies (no MediatR, no AutoMapper). These are design goals, not claims about published code.

## Editions

The project is planned as a paid toolkit with a free community edition published in this repository. Scope and terms of each edition are not final, and the community edition is not published yet.

## About the author

Built by **Ricardo Ferreira**, a senior software engineer from Brazil with 20+ years of experience designing and running backend systems, most of them on .NET/C#. This toolkit is meant to distill billing lessons from production systems. The code, its tests and the design decisions behind it are not published yet; each will be added here as it is ready.

Open to interesting conversations about backend engineering, billing systems, and remote work. Reach out here on GitHub.

## Contributing

There is no code to contribute to yet. Questions and suggestions are welcome as GitHub issues. Pull requests with code will be considered once the first code is published.

## License

[MIT](LICENSE). The license applies to what is published in this repository.
