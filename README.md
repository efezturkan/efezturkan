# Efe Öztürkan

**Full-stack developer building TypeScript products end to end: typed APIs, web, and iOS.**
I take ideas from specification to production, with tests, CI and release checks gating every step.

## Selected work

### Crosscut: cinema trivia and strategy game, live on the App Store
[**App Store**](https://apps.apple.com/app/crosscut-cinema-duel/id6840294898) · [**Play on the web**](https://crosscutgame.vercel.app) · [Source code](https://github.com/efezturkan/cine-tactico)

| | |
|---|---|
| **Product** | 3×3 strategy board with bots, a daily shared board and optional online matches and private rooms. Offline play needs no account; no ads. |
| **Stack** | Next.js 14 (static export), React 18, TypeScript, Tailwind CSS, Capacitor 8 |
| **Engineering** | UI-independent pure-TypeScript game engine, 95-suite regression tests, Playwright end-to-end tests, GitHub Actions CI, server-validated online play, automated bundle checks before each release |
| **Data** | Film catalogue derived from Wikidata (CC0); no copyrighted posters or stills shipped |

### Bulveral: marketplace for home health and care services <sub>in active development</sub>
A platform that connects independent professionals and care providers with people looking for home health and care services. Providers go live only after administrative approval. Consent, visibility rules and audit logging are first-class parts of the design, in line with KVKK requirements.

- **API:** Fastify 5, Drizzle ORM, Zod contracts shared with the web client, PostgreSQL and Auth on Supabase
- **Web:** Next.js 16, React 19, with customer, provider and admin interfaces
- **Delivery:** Dockerised production stack, idempotent migrations, preflight checks, Playwright smoke tests

Source is private while the product is being built.

## Tech

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?logo=fastify&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-06B6D4?logo=tailwindcss&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?logo=capacitor&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white)

## How I work

- Specification first, then typed contracts, then code.
- Nothing ships without passing tests, type checks and CI.
- Privacy by default: local-first data, explicit consent, audit trails.
