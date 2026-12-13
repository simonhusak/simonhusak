# Hi, I'm Šimon Husák

**Full-stack and AI product engineer.** I build and run products alone, from schema to production.

[shusak.eu](https://shusak.eu) | [CV](https://shusak.eu/cv) | [LinkedIn](https://www.linkedin.com/in/simonhusak/) | business@shusak.eu

## What I'm building

- **[assymt.com](https://assymt.com)**: AI stock-signal SaaS with paying subscribers. Co-founder and sole engineer. LLM pipelines write to a Neo4j knowledge graph, Stripe billing, 5,600+ automated tests.
- **[netrack.app](https://netrack.app)**: net worth tracker with a production MCP server (101 tools), OAuth 2.1 and Postgres row level security. Listed in Interactive Brokers Client Portal.
- **[lomto.eu](https://lomto.eu)**: online store shipping to 25 EU countries. Stripe, concurrency-safe stock handling in Postgres, real orders since launch.
- **[osvcalc.cz](https://osvcalc.cz)**: free tax calculator for Czech freelancers with a public REST API and an open MCP server at `osvcalc.cz/api/mcp`.

More, with architecture notes: [shusak.eu](https://shusak.eu).

## Public code

Product code is private. These repositories are public:

- [reservations](https://github.com/simonhusak/reservations): self-hosted reservation system with no overbooking under concurrency (Postgres advisory lock per day), a 100% coverage gate in CI and a hardened Docker Compose deployment.
- [TicketsBooking](https://github.com/simonhusak/TicketsBooking): Laravel 13 event-ticket reservation API with overselling-safe concurrency.
- [CirclesTangents](https://github.com/simonhusak/CirclesTangents): interactive canvas app that computes all common tangent lines of circles.
- [NotesApp](https://github.com/simonhusak/NotesApp): small PHP and TypeScript code sample.

## Tech

TypeScript, React, Next.js, PHP (Symfony), PostgreSQL, Stripe, OAuth 2.1, MCP, LLM pipelines (Claude, Gemini, n8n), Neo4j, Docker, Vercel. Full list in my [CV](https://shusak.eu/cv).

Czech (native), English (C1), Spanish (B2), Russian (B2).
