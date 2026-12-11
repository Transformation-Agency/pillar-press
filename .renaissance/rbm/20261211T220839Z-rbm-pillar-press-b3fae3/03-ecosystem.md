# Ecosystem brief — pillar-press

## 1. Identity

Public GitHub repository Transformation-Agency/pillar-press, default branch main, pinned commit `3514c6403e2b3bb4db3766f0313ccb8760be5460`, license MIT. Local checkout of that commit was clean at bind time. Package version in `package.json` and `src-tauri/Cargo.toml` is 0.2.2. GitHub releases list v0.2.2 as the newest non-draft release (2026-07-01).

source: package.json, src-tauri/Cargo.toml, LICENSE, 01-source.md, 00b-preflight.md
confidence: observed

## 2. Declared purpose

Root README, first prose line: "A local-first desktop app for turning raw ideas, research, and drafts into publication-ready content."

`docs/README.md`: "Pillar Press is the local-first desktop publishing and editorial operations app."

`docs/DESKTOP_LOCAL_FIRST.md`: "This repo contains the local-first Tauri desktop build of Pillar Press Editorial Desk."

`app/layout.tsx` metadata description: "Local-first content generation workstation".

`docs/saas-product-contract.md` opens on a different job: "This is the Stage 0 contract for converting the hosted Pillar Press web app into a production subscription SaaS." It also says "No stage should weaken the desktop path."

source: README.md, docs/README.md, docs/DESKTOP_LOCAL_FIRST.md, app/layout.tsx, docs/saas-product-contract.md
confidence: observed

## 3. Domain and problem space

The tree is an editorial workstation. A person keeps campaigns, reference rules, and pieces, gathers outside material, talks on a desk, runs a fixed review, accepts or rejects a proposed revision, and produces platform-shaped outputs, book chapters, letters, and optional media. The desktop path stores that on the machine. A hosted path adds accounts, Stripe plans, quotas, and a job table. Those are two runtimes in one repository, with the desktop named as the default.

source: README.md, docs/BUILD_BRIEF.md, docs/saas-product-contract.md, lib/local/mode.ts
confidence: observed

## 4. Who it is for

README names creators, founders, researchers, consultants, and editorial teams. The data model adds two roles inside a workspace: author (full) and assistant (cannot edit references). Desktop mode provisions one local owner. Hosted mode expects a signed-in account. Operators also appear: release workflows, support endpoints, and billing webhooks.

source: README.md, docs/DATA_MODEL.md, docs/BUILD_BRIEF.md
confidence: observed

## 5. Runtime and platform

TypeScript and JavaScript on Next.js 15 (standalone) with React 19 in a static browser shell. Rust Tauri 2 shell. SQLite via better-sqlite3 for local-first; Postgres/Drizzle and Supabase for hosted. Desktop launcher starts a private local server and a Gather scheduler. UI sources are `public/*.jsx` and `public/*.js`. `public/index.html` loads a compiled bundle from `public/build/`, and that directory is not in this commit.

source: package.json, next.config.mjs, src-tauri/Cargo.toml, public/index.html, 02-inventory.md
confidence: observed

## 6. Adjacent ecosystem

Direct dependencies named in `package.json` include Next, React, Tauri API and updater/process plugins, better-sqlite3, drizzle-orm, pg, Supabase client, Stripe, Anthropic SDK, googleapis, cheerio, mammoth, youtube-transcript, zod, fast-xml-parser. Dev dependencies include the Tauri CLI, Vitest, tsx, Puppeteer. In-tree providers and protocols: Ollama, Docker Model Runner, LM Studio, OpenAI-compatible HTTP, OpenAI, Anthropic, Gemini, xAI/Grok, ElevenLabs, Hedra, Google Drive, RSS, web search, scrape, journals, X, YouTube, whisper.cpp. Stripe is the hosted billing rail.

source: package.json, README.md, lib/gather/index.ts, docs/DESKTOP_LOCAL_FIRST.md
confidence: observed

## 7. Paper trail

- README.md — local-first desktop product, feature list, v0.2.1 download badges, in-app update note.
- CHANGELOG.md — Unreleased notes and a 0.1.0 section; no 0.2.x section.
- docs/README.md — read order and desktop runtime table.
- docs/DESKTOP_LOCAL_FIRST.md — Tauri, SQLite, empty campaign start, model setup, backups.
- docs/BUILD_BRIEF.md — feature scope; points at `prototype-reference/`, which is not in the tree.
- docs/DATA_MODEL.md — entities; still says to seed eleven campaign names.
- docs/saas-product-contract.md — hosted subscription stages, desktop must stay intact.
- docs/PRODUCTION_READINESS.md — release gates; says no auto-updater feed yet.
- docs/release-workflows.md — updater manifest workflow and signing secrets by name only.
- docs/API_SPEC.md, docs/GATHER_BRIEF.md, docs/LOCAL_DEV.md, docs/WEB_DEPLOY.md — present; not fully read.
- docs/production-readiness-audit/, docs/security-audit/, docs/ux-audits/, docs/ux-readiness-audit/ — dated 2026-06-24; sampled only where they conflict with later code.
- package.json — version 0.2.2, scripts, dependencies; no description field.
- src-tauri/Cargo.toml — version 0.2.2, description "Pillar Press".
- .github/workflows — desktop CI, macOS release, Windows build, updater manifest. No issue templates found.

source: paths above
confidence: observed

## 8. What we did not read

Cap for the vision walk is 200 files. This pass read the papers listed above in full or in named sections, plus entry files (`middleware.ts`, `next.config.mjs`, `app/layout.tsx`, `lib/local/mode.ts`, `lib/seed-data.ts`, `lib/gates.ts` head, `lib/gather/index.ts`, `public/generators.js` platform table, `public/app.jsx` in sections, `public/index.html`, `src-tauri/src/main.rs` around plugin registration, `lib/local/database.ts` campaign insert). It did not read all 271 TypeScript files, all 86 test files, all route handlers, or the whole of `src-tauri/src/main.rs`. Inventory omitted lockfiles, `public/vendor`, `.git`, and the two `.env*.example` files. No product script, test, or browser session was run.

source: 02-inventory.md and the read set of this run
confidence: observed
