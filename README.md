<img src="assets/r4v3nz.svg" width="100%" alt="r4v3nz" />

# Vinicius Rodrigues, software engineer

I take systems from idea to production: product, backend, frontend, infrastructure and machine learning. At NG Promotora, I operate applications that peak at 7,000 requests per minute. I studied Information Security and apply that knowledge to what I build.

> Levo sistemas da ideia à produção: produto, backend, frontend, infraestrutura e aprendizado de máquina. Na NG Promotora, opero aplicações com picos de 7 mil requisições por minuto. Cursei Segurança da Informação e aplico esse conhecimento no que desenvolvo.

**[Portfolio](https://r4v3nz.github.io/en/) · [Portfólio](https://r4v3nz.github.io/)** · [LinkedIn](https://www.linkedin.com/in/viniciusrodriguesjose/) · [Email](mailto:vinicius.rjose@outlook.com) · [TryHackMe](https://tryhackme.com/p/r4v3nz)

## Work · Projetos

### [Corby](https://corby.g9promotora.com.br)

`Laravel` `Redis` `Next.js`

A subscription platform for credit sellers. Payment webhooks only notify: credit is recorded after the system confirms the amount at the gateway. Balances are a ledger, checked daily.

> Plataforma por assinatura para vendedores de crédito. O webhook de pagamento só avisa: o crédito entra depois que o sistema confirma o valor no gateway. O saldo é um extrato conferido todos os dias.

### [Clube G9](https://clube.g9promotora.com.br)

`Next.js` `TypeScript` `Laravel`

A referral program with Pix withdrawals, in production. The database guarantees a single open withdrawal per person, even with simultaneous taps.

> Programa de indicação com saque via Pix, em produção. O banco de dados garante um único saque em andamento por pessoa, mesmo com dois toques simultâneos.

### Argon

`Laravel` `Horizon` `Next.js`

An internal system with more than ten bank integrations, in production. Each bank has its own queue. If one slows down, the others keep responding.

> Sistema interno que reúne mais de dez integrações bancárias, em produção. Cada banco tem fila própria. Se um deles fica lento, os outros continuam respondendo.

### Lead platform · Plataforma de leads

`Go` `PostgreSQL` `OpenTelemetry`

Designed for 300,000 leads per day. The queue lives in PostgreSQL, with no broker: the lead and its job are written in the same transaction.

> Projetada para 300 mil leads por dia. A fila fica no PostgreSQL, sem broker: o lead e a tarefa são gravados na mesma transação.

### Approval model · Modelo de aprovação

`Python` `CatBoost`

Prioritizes paid bank queries. In offline testing, it kept 99% of approvals with 39% fewer queries.

> Prioriza consultas pagas a bancos. No teste offline, manteve 99% das aprovações com 39% menos consultas.

The code for these projects is private. I'm happy to walk through the technical decisions.

> O código desses projetos é privado. Posso explicar as decisões técnicas em uma conversa.

## Technologies · Tecnologias

<img src="assets/stack.svg" width="100%" alt="Go, TypeScript, PHP, Python, Laravel, Next.js, React, PostgreSQL, Redis, Docker, Amazon S3, Linux" />

## Commits over the past year · Commits no último ano

<img src="https://raw.githubusercontent.com/r4v3nz/r4v3nz/output/snake.svg?v=2" width="100%" alt="Snake moving through the commit calendar of the past year" />
