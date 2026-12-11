# RBM vision and audit — Pillar Press

Run: `20261211T220839Z-rbm-pillar-press-b3fae3`
Repository: Transformation-Agency/pillar-press
Pinned commit: `3514c6403e2b3bb4db3766f0313ccb8760be5460` (main at bind time)
Mode: Roman Bridge sanctum (one reader). Skill roman-bridge-method-bot 1.1.0.
Ledger: `.renaissance/rbm/20261211T220839Z-rbm-pillar-press-b3fae3/`

Humans attest. This document does not ratify the vision sentence.

## Story of what is there

Someone wanted a writing desk that stays on their own computer. The front of this project says that plainly: take a rough idea, research, or a draft, and shape it into something ready to publish, without giving the files or the model choice away. The code is built in that direction. A new desk starts with an empty shelf. The person makes a campaign and writes the rules in their own voice.

Looking through the files showed the rooms of that desk. There is a place to talk through an idea, a library of pieces, a seven-step review, a suggested rewrite, and shorter versions for different places people publish. There is a way to pull in articles and feeds, a way to fuse many notes into one draft, a book path, letters, and a studio for pictures and voice. There is also a second door: a website with accounts, trials, and payments. Some of the written guides still describe an older room. They tell you the latest download is an earlier version, that eleven campaigns should already be waiting, that one of the posting formats is LinkedIn, and that the app cannot update itself. The program and the published release disagree. The newest release on GitHub is 0.2.2, a new install does not preload those campaigns, the posting list in the program ends with Threads, and an updater is wired in. The old prototype folder those guides point to is not in this copy. The tests are written and were not run. Nobody opened the app.

What remains is a human sentence. Paul needs to say what this project is for finishing, or to change the sentence this run proposed. Until that sentence is accepted or rewritten, the next building stage should wait.

## Observed core purpose

The default papers and the default runtime agree. `README.md` calls Pillar Press "a local-first desktop app for turning raw ideas, research, and drafts into publication-ready content." `docs/README.md` and `docs/DESKTOP_LOCAL_FIRST.md` describe a Tauri shell, a packaged Next.js server, and SQLite in app data. The code that matches that story is the desk, the library, seven review gates, revision, platform outputs, Gather, Weave, Book, Letter, and Studio.

A hosted subscription path is also real. `docs/saas-product-contract.md` is a staged migration onto auth, Stripe, entitlements, and jobs, and it says no stage should weaken the desktop path. That path is part of the tree. It is not the purpose the desktop release is built to achieve.

Purpose test, from the files: a person can start from an empty campaign on their own machine, keep their own voice rules there, and move one piece from a desk draft through review and revision into exportable publication outputs without a hosted account.

## Proposed vision statement

Unattested proposal, also stored as `aimQuote` in `studio-cards.json`:

> Pillar Press is the local editorial press that keeps a creator's voice, research, and drafts on their own machine and walks each piece from a desk conversation through review, revision, and publication-shaped outputs the author can stop, edit, or export.

### Human attestation

- [ ] I attest the proposed sentence as the aim for Da Vinci.
- [ ] I rewrite the sentence below, and that replacement is the aim.
- [ ] I reject the sentence and hold Da Vinci.

Replacement:

> 

Attestor: Paul. Date: ________.

Optional rank of the hosted track, if the sentence stays:

- [ ] Hosted SaaS stays adjacent. Desktop launch must not require it.
- [ ] Both tracks are one product, and the desktop remains the default runtime.

## Source pin

| Item | Value |
| --- | --- |
| Kind | local git checkout, confirmed against the GitHub commit API |
| Branch at bind | `renaissance/rbm/20261211T220839Z-rbm-pillar-press-b3` at the same commit as `main` |
| Commit | `3514c6403e2b3bb4db3766f0313ccb8760be5460` |
| Subject | Skip Puppeteer browser downloads in CI |
| Tree at bind | clean |
| License | MIT |
| Inventory | 451 regular files, coverage `complete_with_declared_exclusions` |
| Fingerprint | `3ea0b7ed946b3f4226d3594071f978ede7737205c84700cac2d9cc964212e0d0` (not a Git sha) |

The helper's default 4 MiB cap failed on `src-tauri/resources/whisper/models/ggml-tiny.en.bin` (75 MiB). The canonical inventory re-ran with a higher cap and exited 0. Omissions: `.env.example`, `.env.hosted.example`, `.git`, `package-lock.json`, `public/vendor`, `src-tauri/Cargo.lock`. `.gitignore` was not applied. Language counts are the helper's, not a hand edit: TypeScript 271 files, JavaScript 43, Markdown 24, JSON 14, SQL 13, YAML 4, TOML 3, Rust 2, XML 2, CSS 1, HTML 1.

## Codebase breakdown

### Desktop shell

`src-tauri/` is a Tauri 2 app, version 0.2.2 in `Cargo.toml`. Application source for the shell is `src-tauri/src/main.rs`. It registers the process plugin and `tauri_plugin_updater`, builds a native menu, starts a packaged local server, starts a Gather scheduler, and exposes voice-session commands. A tiny English whisper model is vendored under `src-tauri/resources/whisper/models/`. Release workflows live in `.github/workflows/` (`desktop-ci.yml`, `macos-release.yml`, `windows-build.yml`, `publish-updater-manifest.yml`).

### Web runtime

Next.js 15, React 19, standalone output (`next.config.mjs`). The root URL rewrites to `public/index.html`, so the product UI is the static browser shell, and `app/` is the API. `app/layout.tsx` only sets the title and the description "Local-first content generation workstation." `middleware.ts` can require HTTP Basic Auth when `SITE_PASSWORD` is set, and it turns that gate off for hosted SaaS mode so Basic Auth does not cover Supabase sign-in.

`public/index.html` loads `build/desktop.bridge.js` and `build/app.compiled.js`. `public/build` is not in this commit. The JSX and plain scripts under `public/` are the sources the static-shell script is meant to compile. That script was not run.

### Screens in `public/`

`app.jsx` is the shell: navigation, hosted sign-in, and a billing panel. Desk workflows in that file include article, book, letter, other communication, and gather. Library sections include pieces, weave, and studio. Other screen files: `screen-desk.jsx`, `screen-library.jsx`, `screen-workspace.jsx`, `screen-review.jsx`, `screen-revision.jsx`, `screen-outputs.jsx`, `screen-references.jsx`, `screen-weave.jsx`, `screen-studio.jsx`, `screen-gather.jsx`, `screen-book.jsx`, `screen-letter.jsx`. Onboarding is a set of `onboarding-*.js` modules. Editorial logic the browser still ships includes `gates.js`, `generators.js`, `weave.js`, `gather.js`, `book.js`, `exporters.js`, `drive.js`, `studio.js`, and `store.js`.

### API routes under `app/api/`

Campaigns and pieces (including review, revision, outputs, titles), references and style, desk session and chat, Gather sources, items, runs, and schedules, Weave, letter workflows and recipients, media plus Hedra and ElevenLabs, LLM status and test, local file serving, Google Drive, billing (checkout, portal, status, webhook), auth session and config, admin support, background job run, onboarding profile extract, and provider settings.

### Editorial engine

`lib/gates.ts` defines seven gates: strategy, audience, tone, rigor, stress, clarity, self. Findings carry severity must, consider, or note. `public/generators.js` defines the platform table: Substack, Facebook, Instagram, X, Threads, in that derivation order. Server ports live beside it in `lib/generators.ts`, `lib/revision.ts`, `lib/weave.ts`, `lib/exporters.ts`, and `lib/refContext.ts`. Comments still name `prototype-reference/` as the verbatim source. That directory is not in the tree. `tsconfig.json` excludes it.

### Gather, media, models

`lib/gather/index.ts` dispatches rss, web, database, journal, x, and youtube. Provider-neutral LLM code is under `lib/llm/` (OpenAI-compatible, Anthropic, Gemini, Ollama). Media settings and image, audio, and Hedra helpers are under `lib/media*.ts`, `lib/hedra.ts`, and `lib/elevenlabs.ts`. Desktop model choice is documented as local-first, with cloud keys optional (`docs/DESKTOP_LOCAL_FIRST.md`, `lib/providerSettings.ts`, `lib/desktopSettings.ts`).

### Data

Local tables are in `db/local-sqlite-schema.sql`: users, workspaces, memberships, campaigns, references, style, pieces, letters, gather sources and items and schedules, media jobs, desk sessions, settings. `lib/local/database.ts` inserts a campaign with `EMPTY_REFERENCES` from `lib/seed-data.ts`. `CAMPAIGN_NAMES` is an empty list. Hosted Postgres migrations `db/migrations/0000` through `0010` add the core tables plus SaaS plans, entitlements, subscriptions, usage, audit, gather schedules, provider secrets, background jobs, and letters. Drizzle schema is `db/schema.ts`.

### Hosted track

`lib/local/mode.ts` treats the process as hosted when the runtime is hosted or web, the hosted-web flag is on, local-first is explicitly false, or the data backend is Postgres. Billing code is `lib/billing/`. Auth client usage is `@supabase/supabase-js`. Stripe is a direct dependency. The contract's own status notes say checkout, portal, quotas, jobs, and a support readout are started. Team UI is deferred.

### Tests and scripts

`__tests__/` holds 86 Vitest files covering gates, gather, billing, onboarding, desktop local mode, media, and browser-module behavior. `scripts/` holds desktop packaging, signing checks, whisper setup, hosted web launch, and static shell build. None of those commands were run. Grades for "tests pass" and "the app launches" are NOT_TESTED.

## Paper versus tree

| Paper | Tree | Grade |
| --- | --- | --- |
| README latest release v0.2.1 and those download URLs | `package.json` 0.2.2; GitHub release v0.2.2 on 2026-07-01 with installers and `latest.json` | CONTRADICTED |
| CHANGELOG has Unreleased and 0.1.0 | Git history contains "Release v0.2.2"; package is 0.2.2 | CONTRADICTED |
| README platform list includes LinkedIn | `public/generators.js` platforms end at Threads | CONTRADICTED |
| `docs/DATA_MODEL.md` seeds eleven campaign names | `lib/seed-data.ts` exports an empty name list; desktop doc says a clean install starts empty | CONTRADICTED |
| `docs/PRODUCTION_READINESS.md` says no updater feed | `src-tauri/src/main.rs` registers the updater; v0.2.2 assets include `latest.json` | CONTRADICTED |
| June 24 security audit says the updater plugin is not in Cargo.toml | Current Cargo.toml depends on `tauri-plugin-updater` | CONTRADICTED (audit is older than the pin) |
| Briefs call `prototype-reference/` the prompt source of truth | Directory absent | CONTRADICTED |
| SaaS contract says desktop stays intact | Local-first mode and empty seed match that constraint | SUPPORTED as a written rule, NOT_TESTED as runtime |

## Gap

Missing polish and missing agreement, more than a missing desk.

- The compiled browser shell `public/build` is absent. Whether the documented build creates it was not tested.
- Stale sentences can send a later stage to seed eleven campaigns, to treat LinkedIn as a generator, or to remove an updater that the release already publishes.
- Hosted stages are marked started. Team collaboration is named as later. That is unfinished hosted work, not an empty desktop.
- Acceptance commands in `docs/BUILD_BRIEF.md` (typecheck, Vitest, Cargo test, desktop verify) were not run.
- The aim sentence is proposed and unchecked.

## When it is done

Proposal, not a claim about today's runtime. The same desktop press is finished when a person can install it, skip a hosted account, start from an empty campaign, write their own references, and move one piece through the seven gates, the revision, and the platforms the code names, then export or back up on the machine. Optional cloud models and Studio providers stay optional. The website can keep its sign-in and prices without becoming a requirement for the desktop. README, changelog, and the data-model page catch up to v0.2.2, Threads, the empty start, and the updater. The missing prototype folder is not rebuilt.

A child can say it back: the writing desk stays on my computer, it starts empty, it helps me check and shape a piece, and the paid website is a different door.

## Gate board

| Gate | Status |
| --- | --- |
| G0 Intake | PASS |
| G1 Source bind | PASS |
| G2 Inventory | PASS (after a disclosed file-size re-run) |
| G3 Aim | PASS, sentence unattested |
| G4 Seat and canon | PASS, sanctum; four-agent council NOT_RUN |
| G5 Story | PASS |
| G6 Finished picture | PASS, one combined letter; three extra letters NOT_RUN |
| G7 Report | PASS |
| G8 Publication | PASS. Draft PR https://github.com/Transformation-Agency/pillar-press/pull/3. Not a merge. |

## What this run did not do

It did not install dependencies, run tests, open the UI, edit product code, merge, deploy, or attest the aim. It did not read every TypeScript file. It did not recompute the skill-archive digest named in the dispatch. The ledger manifest, once sealed, detects ordinary edits. It is not a signature.
