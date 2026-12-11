# Seat

## Q1 Purpose

What is the core purpose this piece of software is built to achieve?

The implemented center is a local-first editorial workstation. `README.md` lines 5 and 64–71, `docs/README.md`, and `docs/DESKTOP_LOCAL_FIRST.md` say it turns ideas, research, and drafts into publication-ready work on the user's machine. The code agrees on the job even where the brochure is stale: empty local campaigns (`lib/seed-data.ts`), seven gates (`lib/gates.ts`), platform outputs (`public/generators.js`), Gather (`lib/gather/index.ts`), and screens for desk, library, weave, studio, book, and letter (`public/app.jsx`). A second, hosted subscription path is also implemented far enough to have schema, Stripe routes, entitlements, and a sign-in screen (`docs/saas-product-contract.md`, `lib/local/mode.ts`, `public/app.jsx` HostedAuthScreen). The contract says that path must not weaken the desktop. The core purpose supported by both the primary papers and the default runtime is the local press, not the subscription catalog.

Purpose test: a person can start from an empty campaign on their own machine, keep their own voice rules there, and move one piece from a desk draft through review and revision into exportable publication outputs without a hosted account.

## Q2 Finished state

What would this repository's software stack work like in its finished state?

The same stack, finished, is a desktop app a person installs, opens, and uses offline of any Pillar Press account. The Tauri shell starts the packaged Next server on localhost, opens SQLite in app data, and shows the desk. First run asks for voice and a model only as far as the onboarding papers already describe, and it does not save a profile until the person accepts it (`docs/DESKTOP_LOCAL_FIRST.md`). They create a campaign, fill references, gather or talk or weave until a piece exists, run the seven gates, read the proposed revision, generate the platform set that the code actually names, assemble a book or letter when they choose, and export or back up locally. Optional cloud models and Studio providers stay opt-in. The hosted SaaS door can keep working for people who use the web deployment, with its own auth and quotas, and a desktop launch does not require it. Inferences about "finished" polish (every acceptance check in `docs/BUILD_BRIEF.md` passing on a clean machine) are proposals, not current proof. Grade for those checks: NOT_TESTED.

## Q3 Gap

What is the gap between where we are now and that finished state?

Missing polish and missing agreement, more than a missing desk. The desk, gates, generators, gather, billing, and desktop shell are present as source. Gaps the files support:

- `public/index.html` loads `build/app.compiled.js` and `build/desktop.bridge.js`, and `public/build` is not in this commit. The static shell the HTML expects is a build product, not a checked-in file. Whether `npm run desktop:build-static-shell` produces it was NOT_TESTED.
- Papers disagree with code: README download badges and "latest release" text say v0.2.1 while `package.json` and the GitHub release list say v0.2.2; CHANGELOG has no 0.2.x section; README lists LinkedIn outputs while `public/generators.js` lists Threads; `docs/DATA_MODEL.md` still says seed eleven campaigns while `CAMPAIGN_NAMES` is empty; `docs/PRODUCTION_READINESS.md` says there is no updater feed while `src-tauri/src/main.rs` registers the updater plugin and the v0.2.2 release includes `latest.json`.
- `prototype-reference/` is cited as the prompt source of truth and is not in the tree. The ports in `lib/` and `public/` are the available text. Do not invent the missing folder.
- Hosted stages in the SaaS contract are marked started, not closed. Team collaboration is explicitly deferred. That is unfinished hosted product, not a hole in the local desk.
- Acceptance commands in `docs/BUILD_BRIEF.md` (typecheck, test, cargo test, desktop verify) were NOT_TESTED this run.
- June 2026 audit docs lag the updater and release scripts. Using them as the current safety picture would be a mistake. Inference: they are historical unless re-read against the pin. This seat did not re-read them in full.

## Q4 Child sequence

What would a child with no context need to see and or hear first, then second, then third, in order to understand what this is for?

### First

- See: a computer with an app named Pillar Press and an empty shelf where campaigns will go, not eleven ready-made names.
- Hear: This is a writing desk that stays on your computer. You bring the idea. It does not start with someone else's stories already loaded.

### Second

- See: one piece moving through a review with seven marked passes, then a suggested rewrite, then shorter versions for different places people post.
- Hear: It reads your draft against rules you wrote, suggests changes, and shapes copies for the places you publish. You still decide what to keep.

### Third

- See: a second door labeled for the website, with a sign-in and a plan price, beside the desktop app that does not ask for that account.
- Hear: There is also a website version that can charge for use. The desk on your computer is the main thing, and it is not supposed to need that website.

## Evidence

- README.md:5,64–71,86 — purpose, workflow, LinkedIn in the feature list
- package.json:3 — version 0.2.2
- CHANGELOG.md — Unreleased and 0.1.0 only
- docs/DATA_MODEL.md:28 — seed eleven names
- lib/seed-data.ts:24 — CAMPAIGN_NAMES empty
- public/generators.js:108–118 — Threads, not LinkedIn
- lib/gates.ts:20–27 — seven gates
- public/index.html:21,41 — compiled shell paths
- docs/PRODUCTION_READINESS.md:74–75 — no updater feed
- src-tauri/src/main.rs:1891 — updater plugin registered
- docs/saas-product-contract.md:1–7,45–46 — hosted track must not weaken desktop
- 00b-preflight.md — GitHub release v0.2.2

## Inferences

- The proposed vision sentence names the desktop press as the aim and the hosted path as adjacent. That ranking follows the README, the mode switch, and the SaaS contract's own "do not weaken desktop" line. A human can rank them differently. Confirmation is attestation, not another file read.
- A clean desktop launch shows the static shell only after a build step creates `public/build`. Confirm by running the documented build, which this run did not do.

## What I did not read

Most route handler bodies, most of `src-tauri/src/main.rs`, the full audit directories, `docs/API_SPEC.md` beyond its name in the docs index, test bodies, lockfiles, and vendor bundles. No test run and no UI session.
