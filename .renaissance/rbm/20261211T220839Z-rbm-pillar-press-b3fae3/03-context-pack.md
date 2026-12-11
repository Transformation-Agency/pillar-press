# Context pack — pillar-press @ 3514c6403e2b3bb4db3766f0313ccb8760be5460

Bounded excerpts for the sanctum seat. Quotes are short. Line numbers refer to the pinned tree.

## README purpose

`README.md` lines 5 and 64–71:

> A local-first desktop app for turning raw ideas, research, and drafts into publication-ready content.

> Pillar Press gives you a local editorial workstation for moving from idea to publication. Capture a thread on the Desk, send the best response to Library, turn pieces into drafts, run review and revision passes, generate platform outputs, assemble book chapters, and create supporting media prompts or assets.

Line 86 lists platform outputs as "Substack, Facebook, Instagram, LinkedIn, and X."

Lines 42–55 call v0.2.1 the latest release and say signed in-app updates exist once an updater-enabled build is installed. Download links point at `v0.2.1` asset names.

## Version papers

`package.json` line 3: `"version": "0.2.2"`. `src-tauri/Cargo.toml` line 3: `version = "0.2.2"`. `CHANGELOG.md` has `## [Unreleased]` and `## [0.1.0] — 2026-06-09` only.

GitHub `list_releases` (preflight): newest release tag v0.2.2, published 2026-07-01T00:25:18Z, assets include `latest.json` and desktop installers. Not a file in the tree.

## Desktop default

`docs/DESKTOP_LOCAL_FIRST.md` lines 109–112: the runtime creates a local owner and workspace and does not preload campaigns. A clean install starts empty. `lib/seed-data.ts` lines 3–7 and 24: "no preloaded campaign list"; `export const CAMPAIGN_NAMES = []`. `lib/local/database.ts` lines 568–570 insert `EMPTY_REFERENCES` when a campaign is created.

`docs/DATA_MODEL.md` line 28 still says: "Seed the 11 names on workspace creation." `docs/BUILD_BRIEF.md` lines 62–64 say the former prototype campaign list is not seeded.

## Editorial engine

`lib/gates.ts` lines 20–27 name seven gates: strategy, audience, tone, rigor, stress, clarity, self. `public/generators.js` lines 108–118 define platforms substack, facebook, instagram, x, threads. Threads is in the code. LinkedIn is not a platform id there.

`lib/gather/index.ts` lines 3 and 59–60: source kinds rss, web, database, journal, x, youtube, dispatched by `runConnector`.

## Two runtimes

`lib/local/mode.ts` lines 11–28: hosted when runtime is hosted or web, `PILLAR_PRESS_HOSTED_WEB` is truthy, local-first is explicitly false, or `DATA_BACKEND` is postgres. Otherwise local-first when the local-first flag, sqlite backend, or a db path is set.

`docs/saas-product-contract.md` lines 1–7 and 45–46: staged SaaS migration that "preserves the current desktop/local-first app" and "No stage should weaken the desktop path."

`next.config.mjs` lines 3–9: `output: "standalone"` and a rewrite of `/` to `/index.html`.

`public/index.html` lines 21 and 41 load `build/desktop.bridge.js` and `build/app.compiled.js`. `public/build` is not in the tree (`ls` found no such directory).

## Updater disagreement

`docs/PRODUCTION_READINESS.md` lines 74–75: "The app does not ship an auto-updater feed yet." `src-tauri/src/main.rs` line 1891 registers `tauri_plugin_updater`. `docs/release-workflows.md` lines 9–10 describe `.github/workflows/publish-updater-manifest.yml` publishing `latest.json`. The 2026-06-24 security audit says the updater plugin is not enabled in Cargo.toml; current `src-tauri/Cargo.toml` depends on `tauri-plugin-updater`. Those June audits were not re-verified against every later line.

## Missing prototype directory

`docs/BUILD_BRIEF.md` line 4 and `lib/gates.ts` lines 4–6 call `prototype-reference/` the source of truth for prompts. A glob of `prototype-reference/**` returned no files. `tsconfig.json` excludes that path. Living prompt code observed in this run is `lib/gates.ts` and `public/generators.js` (and sibling `lib/*.ts` ports named in comments, not all opened).

## Tests present, not run

Inventory counted 86 files under `__tests__/` by later glob (`__tests__/**/*.{ts,tsx}`). This run did not execute `npm test` or any repository script. Grade for test success: NOT_TESTED.
