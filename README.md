<img src="assets/r4v3nz.svg" width="100%" alt="r4v3nz" />

# Vinicius Rodrigues, software engineer

I take systems from idea to production: product, backend, frontend, infrastructure and machine learning. At NG Promotora, I operate applications that peak at 7,000 requests per minute. I studied Information Security and apply that knowledge to what I build.

[LinkedIn](https://www.linkedin.com/in/viniciusrodriguesjose/) · [Email](mailto:vinicius.rjose@outlook.com) · [TryHackMe](https://tryhackme.com/p/r4v3nz) · [Português](README.pt-BR.md)

## Work

**[Corby](https://corby.g9promotora.com.br)**, a subscription platform for credit sellers, in pilot.<br>
Payment webhooks only notify: credit is recorded after the system confirms the amount at the gateway. Balances are a ledger, checked daily. `Laravel` `Redis` `Next.js`

**[Clube G9](https://clube.g9promotora.com.br)**, a referral program with Pix withdrawals, in production.<br>
The database guarantees a single open withdrawal per person, even with simultaneous taps. `Next.js` `TypeScript` `Laravel`

**Argon**, an internal system with more than ten bank integrations, in production.<br>
Each bank has its own queue. If one slows down, the others keep responding. `Laravel` `Horizon` `Next.js`

**Lead platform**, designed for 300,000 leads per day.<br>
The queue lives in PostgreSQL, with no broker: the lead and its job are written in the same transaction. `Go` `PostgreSQL` `OpenTelemetry`

**Approval model**, which prioritizes paid bank queries.<br>
In offline testing, it kept 99% of approvals with 39% fewer queries. `Python` `CatBoost`

<sub>The code for these projects is private. I'm happy to walk through the technical decisions.</sub>

## Technologies

<img src="assets/stack.svg" width="100%" alt="Go, TypeScript, PHP, Python, Laravel, Next.js, React, PostgreSQL, Redis, Docker, Amazon S3, Linux" />

## Commits over the past year

<img src="https://raw.githubusercontent.com/r4v3nz/r4v3nz/output/snake.svg?v=2" width="100%" alt="Snake moving through the commit calendar of the past year" />
