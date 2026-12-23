<img src="assets/r4v3nz.svg" width="100%" alt="r4v3nz" />

# Vinicius Rodrigues, engenheiro de software

Levo sistemas da ideia à produção: produto, backend, frontend, infraestrutura e aprendizado de máquina. Hoje, na NG Promotora, opero aplicações com picos de 7 mil requisições por minuto. Cursei Segurança da Informação e aplico esse conhecimento no que desenvolvo.

[LinkedIn](https://www.linkedin.com/in/viniciusrodriguesjose/) · [E-mail](mailto:vinicius.rjose@outlook.com) · [TryHackMe](https://tryhackme.com/p/r4v3nz) · [English](README.en.md)

## Projetos

**[Corby](https://corby.g9promotora.com.br)**, plataforma por assinatura para vendedores de crédito, em fase piloto.<br>
O webhook de pagamento só avisa: o crédito entra depois que o sistema confirma o valor no gateway. O saldo é um extrato conferido todos os dias. `Laravel` `Redis` `Next.js`

**[Clube G9](https://clube.g9promotora.com.br)**, programa de indicação com saque via Pix, em produção.<br>
O banco de dados garante um único saque em andamento por pessoa, mesmo com dois toques simultâneos. `Next.js` `TypeScript` `Laravel`

**Argon**, sistema interno que reúne mais de dez integrações bancárias, em produção.<br>
Cada banco tem fila própria. Se um deles fica lento, os outros continuam respondendo. `Laravel` `Horizon` `Next.js`

**Plataforma de leads**, projetada para 300 mil leads por dia.<br>
A fila fica no PostgreSQL, sem broker: o lead e a tarefa são gravados na mesma transação. `Go` `PostgreSQL` `OpenTelemetry`

**Modelo de aprovação**, que prioriza consultas pagas a bancos.<br>
No teste offline, manteve 99% das aprovações com 39% menos consultas. `Python` `CatBoost`

<sub>O código desses projetos é privado. Posso explicar as decisões técnicas em uma conversa.</sub>

## Tecnologias

<img src="assets/stack.svg" width="100%" alt="Go, TypeScript, PHP, Python, Laravel, Next.js, React, PostgreSQL, Redis, Docker, Amazon S3, Linux" />

## Commits no último ano

<img src="https://raw.githubusercontent.com/r4v3nz/r4v3nz/output/snake.svg?v=2" width="100%" alt="Cobrinha percorrendo o calendário de commits do último ano" />
