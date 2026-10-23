# Abhineet Saha

I build multi-tenant backends and the tools that keep tenants apart.

Backend & Platform Engineer · TypeScript · PostgreSQL · Next.js · tRPC · CI tooling

Open to remote contract or full-time work.

[Site](https://abhineetsaha.vercel.app) · [LinkedIn](https://linkedin.com/in/abhineetsaha/) · [PyPI](https://pypi.org/project/pyxtrace/)

## Now
- **[pyxTrace](https://github.com/AbhineetSaha/pyxTrace)**: a deterministic performance regression gate for Python CI.
  It counts calls and lines executed instead of timing. 7 runs of unchanged code: 0.0% spread in counts, 3.1% in wall-clock.
  `pyxtrace diff BASE HEAD` exits 1 on a regression and names the function that added the work.
  [Why counting beats timing →](https://abhineetsaha.vercel.app/projects/pyxtrace/counting-instead-of-timing)
- **tenantscope** (in progress): reads the SQL your test suite actually sends and flags queries on tenant
  tables that have no tenant filter, with the call site. For app-layer isolation (Drizzle / Kysely / pg).

## Experience
**Software Engineer (contract), Cooper Square Technologies (Profound)** · Remote · Jan–Aug 2026

ProfoundCMS, a multi-tenant headless CMS. Six-engineer team.
- Removed N+1 queries and cross-tenant scans on PostgreSQL/tRPC endpoints with 1.8–6.5s p99, using indexes and batching.
- Built a route-binding migration engine: destructive URL changes become a confidence-scored, reviewable workflow.
- Wrote 34% of the test suite and the multi-tenant database scoping; fixed 2 SSRF, 1 XSS, 1 CVE.
- Rebuilt the Media Library via blue-green migration; co-led the Sanity → ProfoundCMS migration (~48% of the integration layer).

## Projects
- [UniRGB](https://github.com/AbhineetSaha/UniRGB): one open-source Windows app for PC lighting. It talks to devices directly over HID,
  without vendor software, and lists every device it can't control with the reason. It sends nothing to an AIO pump display
  until you confirm it's your cooler, because other gadgets share the chip. Python standard library only, GPL-3.0.

## Stack
TypeScript · Python · SQL / PL-pgSQL · Node.js · tRPC · FastAPI · React · Next.js (App Router, RSC) · PostgreSQL · Supabase · Redis · Vitest · GitHub Actions · Docker

## Also
B.Tech CSE, VIT-AP (2022–2026), CGPA 9.25 · Technical Lead, Mozilla Open Source Community VIT-AP (12+ members) · Finalist, Google Dev Sprint '25
