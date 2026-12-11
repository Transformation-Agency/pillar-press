# Preflight — Transformation-Agency/pillar-press

Retrieval time: 2026-12-11, during this run (UTC). Access method: Cursor GitHub connector `get_repository` plus a local git checkout already on the publication branch.

## Normalizer

`scripts/normalize_target.py Transformation-Agency/pillar-press` exited 0:

```json
{"access_verified": false, "full_name": "Transformation-Agency/pillar-press", "kind": "github", "owner": "Transformation-Agency", "ref_verified": false, "repo": "pillar-press", "url": "https://github.com/Transformation-Agency/pillar-press"}
```

The normalizer does not prove access. Access was proved separately.

## Connector result

SUPPORTED by `get_repository` for Transformation-Agency/pillar-press:

- full_name: Transformation-Agency/pillar-press
- visibility: public
- private: false
- default_branch: main
- language: TypeScript
- license: MIT
- description: null
- created_at: 2026-06-13T01:13:16Z
- pushed_at: 2026-07-01T00:17:24Z
- open_issues_count: 1
- archived: false
- size: 91632
- homepage: null

`get_commit` for ref `main` returned sha `3514c6403e2b3bb4db3766f0313ccb8760be5460`, message `Skip Puppeteer browser downloads in CI`, author rhh4x0r, committer date 2026-07-01T00:15:54Z. Unsigned.

`list_releases` (page size 5) returned four releases, newest first: v0.2.2 (2026-07-01T00:25:18Z, not draft, not prerelease, 12 assets including `latest.json` and desktop installers), v0.2.1, v0.1.1, v0.1.0. Asset bytes were not downloaded.

## Local checkout

Read-only git inspection before any research files were written:

- branch: `renaissance/rbm/20261211T220839Z-rbm-pillar-press-b3`
- HEAD: `3514c6403e2b3bb4db3766f0313ccb8760be5460`
- local `main`: same sha
- porcelain status: empty (clean)
- upstream: none configured

HEAD equals the connector's `main` tip. No requested ref other than the repository default was supplied. The publication branch name is a new branch pointing at that same commit at intake time.

## Result

Access succeeded. Preflight does not block G1.
