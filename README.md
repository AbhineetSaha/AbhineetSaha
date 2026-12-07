# Abhineet Saha

**Software Engineer building backend systems, data correctness and developer tooling.**

I build the parts of software that have to be right, and the tools that prove they are.

Backend systems · Database engineering · Developer tooling · Software reliability

Open to remote contract and full-time opportunities.

[Portfolio](https://www.abhineetsaha.dev/) · [LinkedIn](https://www.linkedin.com/in/abhineetsaha/) · [GitHub](https://github.com/AbhineetSaha) · [PyPI](https://pypi.org/project/pyxtrace/)

---

## Now

- **[PyxTrace](https://github.com/AbhineetSaha/pyxTrace)** — An open-source performance-regression check for Python CI. It counts function calls and executed lines instead of relying on wall-clock timing. For the same code, input and Python minor version, it produces consistent counts. Published on [PyPI](https://pypi.org/project/pyxtrace/).

- **TenantScope** *(in progress)* — A SQL inspection tool that examines queries executed by a test suite and flags tenant-table queries missing tenant filters, including their application call sites. Designed for application-layer tenant isolation in systems using ORMs and PostgreSQL.

## Experience

### Software Engineer (Contract) — Profound (Cooper Square Technologies Inc.)
*January – August 2026 · Contract engagement via EngManagerXYZ LLC*

- Built a route-rename engine: auto-rebinds at **≥90/100** confidence, flags the rest for review.
- Fixed 3 endpoints at **1.8–6.5s p99** with a set-based query, a composite index and a tenant filter.
- Wrote **34%** of the test suite (∼35 PRs in 5 weeks) and a 560-line tenant-scoping migration.
- Fixed **2 SSRF, 1 XSS and 1 CVE**; rebuilt the Media Library blue-green (**∼1,900 LOC**).
- Co-led the Sanity-to-CMS migration, writing **48%** of the integration layer.

### Engineering Contributor — Cardboard.Trading
*Engineering Contributor · November 2026 – Present*

- Added Pokèmon as a 2nd game to a Rust/WASM catalog on Cloudflare Workers; 186 commits onmain.
- Built a deck-rules validator for server and browser; ported the deck builder TS to Rust.
- Shipped security audit fixes: rate limiting, 1-year HSTS, schema drift check, index tests.
- Built an OpenStreetMap shop atlas with an SSRF-safe verifier; location never leaves the browser.

## Selected Projects

### [UniRGB](https://github.com/AbhineetSaha/UniRGB)

An open-source Windows application for device management and RGB control across five device types. Includes 145 automated tests on Windows CI and an optional hardware helper that exits after 60 seconds of inactivity.

### [LinguaLens](https://www.abhineetsaha.dev/work/lingualens)

An OCR and translation application combining text detection, optical character recognition and translation services to process text from images. Sole author.

### [PostDock](https://postdock.co)

Website engineering and initial digital presence development, including frontend implementation and technical development.

## Research

**Second Author — IEEE Access (2026)**

[An End-to-End Deep Learning Driven Web Application for Multilingual Scene Text Understanding and Translation Using Multi-Scale CBAM and Cross-Attention Mechanism](https://doi.org/10.1109/ACCESS.2026.3752123)

## Technology

**Languages:** Python · Java · JavaScript · TypeScript · Rust · SQL · PL/pgSQL

**Backend & Data:** Node.js · tRPC · FastAPI · PostgreSQL · Redis · Supabase · Drizzle ORM

**Frontend:** React · Next.js · Tailwind CSS

**Infrastructure & Tools:** Cloudflare Workers · Docker · GitHub Actions · Vitest · Git

## Education & Community

**B.Tech — Computer Science and Engineering**  
VIT-AP University · 2022–2026 · CGPA: 9.25

**Mozilla Open Source Community, VIT-AP**  
Technical Contributor · May 2023 – July 2024

**Google Dev Sprint '25**  
Finalist
