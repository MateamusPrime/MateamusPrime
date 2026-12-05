# Matt Franzen

Full-stack engineer. I build the internal tools and products that replace spreadsheets, one-off scripts, and manual review.

I came up through systems analysis and technical project management, which is why I tend to start with the process and the people using it rather than the framework. Currently working on internal platforms and micro-SaaS, heavily augmented by agentic AI tooling.

**Remote. Open to work.** · [mattfranzen.dev](https://mattfranzen.dev) · mwfranzen55@gmail.com

---

### Shipped

**[Operations Toolbox](https://github.com/MateamusPrime/operations-toolbox-case-study)** — internal operations platform in production at an engineering consultancy. 58 tool modules across six utility clients, access control scoped by project and department, Celery background jobs, 60+ SQL migrations. FastAPI · React · PostgreSQL · Docker.\
[Live demo](https://aep-toolbox.vercel.app) · source private, [case study here](https://github.com/MateamusPrime/operations-toolbox-case-study)

**[BreedSuite](https://breedsuite.com)** — multi-tenant SaaS for professional breeders across 16 species. 50+ API modules, Stripe subscription tiers with server-side feature gating, row-level security, P&L reporting, custom report builder. React · Express · Drizzle ORM · PostgreSQL · Stripe.\
Live product, source private.

**[Portfolio RAG chatbot](https://mattfranzen.dev)** — chunking, Voyage AI embeddings, cosine-similarity retrieval over Supabase pgvector, Claude answers grounded in retrieved context. Serverless on Supabase Edge Functions.

### Public code

**[4waychess](https://github.com/MateamusPrime/4waychess)** — four-player chess on a 14×14 board. No published perft reference data exists for this game, so correctness rests on a second independent implementation of the entire ruleset that the fast path is diffed against across millions of random positions. Engine is zero-dependency pure TypeScript, with its purity enforced by architecture tests rather than convention.\
[Play it](https://4waychess.tallystickstudios.com)

**[Cabinetry](https://github.com/MateamusPrime/Cabinetry)** — cabinet design, cut lists, guillotine sheet-nesting optimizer, and job estimating from one model. Pure TypeScript domain layer with no React in it, so the 3D view and the cut list provably come from the same calculation. 89 tests.

**[RouletteSystemTracker](https://github.com/MateamusPrime/RouletteSystemTracker)** — simulates 1,430 combinations of betting system against a live session and ranks them. Also computes whether the leader's lead means anything, correcting for comparing a field that size at once and for the fact that a straight-up bet swings six times harder than an even-money one. It will tell you a 20-spin winner is noise, because it is.

**[Blackwood Manor](https://github.com/MateamusPrime/Blackwood-Manor-Text-Adventure)** — haunted-house text adventure in the browser. 33 hand-drawn ASCII rooms, a 75-alias verb parser, and a fully data-driven world model. Next.js · React · TypeScript.\
[Play it](https://blackwood-manor-text-adventure.vercel.app)

---

### Working with

`TypeScript` `React` `Next.js` `Python` `FastAPI` `Node.js` `Express` `PostgreSQL` `Supabase` `Drizzle ORM` `Docker` `Celery` `Redis` `Stripe` `Power BI` `RAG` `pgvector` `Claude API` `MCP`

---

*Public repos here are source-available for reading and evaluation, not open source. See each repo's LICENSE.*
