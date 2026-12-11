# Canon — pillar-press @ 3514c6403e2b3bb4db3766f0313ccb8760be5460

## Purpose

Pillar Press, as implemented on this commit, is a local-first editorial workstation. The desktop app stores campaigns, references, pieces, research items, and media on the machine, and it runs a fixed path from desk draft through seven review gates, a proposed revision, and platform outputs, with Weave, Gather, Book, Letter, and Studio beside that path. A hosted mode with Supabase auth, Stripe plans, quotas, and background jobs is in the same tree and is documented as additive. The README's LinkedIn output list, v0.2.1 "latest release" badges, and the data-model line about seeding eleven campaigns disagree with `public/generators.js`, the v0.2.2 package and GitHub release, and `lib/seed-data.ts`.

Purpose test: a person can start from an empty campaign on their own machine, keep their own voice rules there, and move one piece from a desk draft through review and revision into exportable publication outputs without a hosted account.

## Finished state

A person installs the desktop app, opens it without a Pillar Press account, and gets an empty workspace. They choose a local or optional cloud model, write their own references, and move one piece through review, revision, and the platforms the generator table actually names (Substack, Facebook, Instagram, X, Threads). Exports and backups stay on the machine. The hosted web app can continue as a separate deployment with its own sign-in and billing, and it is not required for the desktop job. That finished picture is a proposal about this same system. It is not a claim that every acceptance check already passes.

## Gap

The editorial source is largely present. The sharp gaps are agreement and proof, plus one missing build artifact:

- Compiled UI paths in `public/index.html` have no `public/build` directory in this commit. Generation was NOT_TESTED.
- Brochure lines contradict the tree on release number, changelog coverage, LinkedIn versus Threads, seeded campaigns, and whether an updater feed exists.
- `prototype-reference/` is named as prompt authority and is absent. Do not reconstruct it from memory.
- Hosted SaaS stages are marked started. Team collaboration is deferred in the contract. That is unfinished hosted work beside a desktop that already has its main rooms.
- Typecheck, Vitest, Cargo tests, and desktop verifiers were NOT_TESTED.

## Child sequence

### First

- See: an empty campaign shelf in an app that lives on the computer.
- Hear: This writing desk stays on your computer, and it starts empty so the words can be yours.

### Second

- See: one draft with seven review marks, a suggested rewrite, and shorter copies for posting.
- Hear: It checks the draft against your rules and shapes copies for the places you publish. You choose what to keep.

### Third

- See: a website sign-in and a price, next to the desktop app that does not ask for them.
- Hear: A website version can charge for use. The desk on your computer does not need that account.

## Evidence

- README.md — local-first purpose; also v0.2.1 badges and LinkedIn outputs
- docs/DESKTOP_LOCAL_FIRST.md — empty install, SQLite, Tauri
- lib/seed-data.ts — empty campaign name list and blank references
- lib/gates.ts — seven gates
- public/generators.js — five platforms ending in Threads
- public/index.html — compiled shell that is not checked in
- src-tauri/src/main.rs — updater plugin registration
- docs/PRODUCTION_READINESS.md — older "no updater feed" sentence
- docs/saas-product-contract.md — hosted track must not weaken desktop
- 00b-preflight.md — GitHub release v0.2.2 with latest.json

## Inferences

- Ranking the local press as the aim, and the hosted app as adjacent, follows the default papers and `lib/local/mode.ts`. Paul can rank them otherwise. Attestation is the confirmation.
- The static shell is produced by `desktop:build-static-shell` before the HTML can load. That is an inference from the script name and the missing directory, not a build log.

## What we did not read

Full route bodies, most of the Rust launcher, full June audit files, lockfiles, vendor minified libraries, and test bodies. No tests and no browser.

## Next ring

- Full mode was not requested. Four isolated seats were NOT_RUN.
- Language experts were not commissioned.
- Publish only the authorized draft PR of these research files. Do not merge and do not write to main.
- Do not start Da Vinci until a human attests or replaces the sentence in `12-aim.md`.
