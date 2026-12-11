# Evidence index — 20261211T220839Z-rbm-pillar-press-b3fae3

| id | claim | label | source | notes |
| --- | --- | --- | --- | --- |
| E-001 | Repo is public, default branch main, MIT | SUPPORTED | get_repository | 00b-preflight.md |
| E-002 | Pinned sha 3514c6403e2b3bb4db3766f0313ccb8760be5460 matches local HEAD and main | SUPPORTED | git rev-parse; get_commit main | clean tree at bind |
| E-003 | Inventory complete under declared exclusions | SUPPORTED | 02-inventory.md fingerprint 3ea0b7ed946b3f4226d3594071f978ede7737205c84700cac2d9cc964212e0d0 | default cap run was partial and discarded as canonical |
| E-004 | Purpose declared as local-first desktop editorial app | SUPPORTED | README.md:5,64–71; docs/README.md; docs/DESKTOP_LOCAL_FIRST.md | |
| E-005 | Hosted SaaS contract exists and must not weaken desktop | SUPPORTED | docs/saas-product-contract.md:1–7,45–46 | stages marked started, not closed |
| E-006 | Seven editorial gates | SUPPORTED | lib/gates.ts:20–27 | |
| E-007 | Generator platforms are Substack, Facebook, Instagram, X, Threads | SUPPORTED | public/generators.js:108–118 | |
| E-008 | README lists LinkedIn as a platform output | SUPPORTED | README.md:86 | disagrees with E-007 |
| E-009 | Package and Cargo version are 0.2.2 | SUPPORTED | package.json:3; src-tauri/Cargo.toml:3 | |
| E-010 | Newest GitHub release is v0.2.2 and includes latest.json | SUPPORTED | list_releases | assets not downloaded |
| E-011 | README calls v0.2.1 the latest release | SUPPORTED | README.md:42–55 | CONTRADICTED by E-009 and E-010 |
| E-012 | Changelog has 0.1.0 and Unreleased only | SUPPORTED | CHANGELOG.md | no 0.2.x section |
| E-013 | Data model says seed eleven campaign names | SUPPORTED | docs/DATA_MODEL.md:28 | |
| E-014 | Code seeds no campaign names | SUPPORTED | lib/seed-data.ts:24 CAMPAIGN_NAMES = [] | CONTRADICTS E-013 |
| E-015 | Production readiness says no updater feed | SUPPORTED | docs/PRODUCTION_READINESS.md:74–75 | |
| E-016 | Updater plugin is registered | SUPPORTED | src-tauri/src/main.rs:1891 | CONTRADICTS E-015 together with E-010 |
| E-017 | prototype-reference directory is in the tree | CONTRADICTED | glob prototype-reference/** empty; still cited by docs/BUILD_BRIEF.md and lib/gates.ts | |
| E-018 | index.html loads a compiled shell that is not in the commit | SUPPORTED | public/index.html:21,41; ls public/build absent | build script NOT_TESTED |
| E-019 | Local versus hosted mode is explicit | SUPPORTED | lib/local/mode.ts:11–28 | |
| E-020 | Tests pass | NOT_TESTED | __tests__ files exist; npm test not run | skill forbids product scripts and installs |
| E-021 | UI behaves as the screens suggest | NOT_TESTED | no browser session | cost guardrail |
| E-022 | Proposed vision sentence is Paul's aim | UNKNOWN | 12-aim.md unchecked | agent must not ratify |
| E-023 | Dispatch skill sha256 prefix matches the pin | UNKNOWN | archive not hashed | SKILL.md version 1.1.0 at a95caa2 was read |
| E-024 | Desktop install starts SQLite and an empty workspace | NOT_TESTED | docs and lib/local/database.ts describe it; app not launched | |
