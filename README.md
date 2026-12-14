# Efe Öztürkan

Full-stack developer. I build TypeScript products from typed APIs to iOS apps, and I take them from specification to release with tests and CI at every step.

## Selected work

### Crosscut, live on the App Store
[App Store](https://apps.apple.com/app/crosscut-cinema-duel/id6840294898) · [Play on the web](https://crosscutgame.vercel.app) · [Source code](https://github.com/efezturkan/cine-tactico)

Cinema trivia and strategy game for iPhone. Two clues cross on a 3×3 board and you have 12 seconds to name the film that fits both. It has bots, a daily board shared by all players, and online matches and private rooms. Offline play needs no account.

| | |
|---|---|
| Stack | Next.js 14 (static export), React 18, TypeScript, Tailwind CSS, Capacitor 8 |
| Engineering | Pure-TypeScript game engine independent of the UI, 95 test suites, Playwright end-to-end tests, GitHub Actions CI, server-validated online play, checks on the compiled bundle before each release |
| Data | Film catalogue derived from Wikidata (CC0); no posters or film stills |

### Bulveral, in development
[Case study](https://github.com/efezturkan/bulveral-case-study)

Marketplace that connects independent professionals and care providers with people looking for home health and care services. Providers go live only after administrative approval. The API handles consent, visibility rules and audit logging, and the repository documents its security and KVKK approach. The source is private; the case study covers the problem, design decisions and architecture.

| | |
|---|---|
| API | Fastify 5, Drizzle ORM, Zod contracts shared with the web client, PostgreSQL and Auth on Supabase |
| Web | Next.js 16, React 19; customer, provider and admin interfaces |
| Delivery | Docker production stack, idempotent migrations, preflight checks, Playwright smoke tests |

## Tools

TypeScript, React, Next.js, Fastify, PostgreSQL, Supabase, Tailwind CSS, Capacitor, Playwright, Docker, GitHub Actions, Vercel.
