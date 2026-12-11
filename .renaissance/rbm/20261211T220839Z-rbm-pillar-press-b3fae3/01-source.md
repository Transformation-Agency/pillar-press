# Source identity — Transformation-Agency/pillar-press

- source kind: local-git, confirmed by connector-bind
- not a clone performed by this run, and not an uploaded snapshot
- owner/repo: Transformation-Agency/pillar-press
- default branch: main
- resolved commit: `3514c6403e2b3bb4db3766f0313ccb8760be5460`
- commit subject: Skip Puppeteer browser downloads in CI
- tree sha from the commit object: `cfa13bc07e22db94ec3e44266a93196be980afaa`
- local branch at inspection: `renaissance/rbm/20261211T220839Z-rbm-pillar-press-b3`
- dirty at G1 inspection: no
- requested ref: none beyond the repository. The publication branch was already checked out at the same commit as `main`.
- remote URL: not copied into this ledger (the local remote uses credential material)

## Binding checks

| Check | Grade | Evidence |
| --- | --- | --- |
| Local HEAD equals connector `main` | SUPPORTED | `git rev-parse HEAD` and `get_commit` ref main both returned `3514c6403e2b3bb4db3766f0313ccb8760be5460` |
| Working tree clean before research writes | SUPPORTED | `git status --porcelain` empty before ledger files |
| This working tree is a published release tag | NOT_TESTED | Releases exist on GitHub; this run did not `git describe` or compare the tag object to HEAD beyond the shared history message "Release v0.2.2" on parent-side log line `30be1e80e0676d39177f80ba0cfab2b22fa49450` |
| Git identity unverified | CONTRADICTED | Identity was checked as above |

Parent of HEAD, from local `git log`: `30be1e80e0676d39177f80ba0cfab2b22fa49450` subject `Release v0.2.2` (2026-06-30 18:12:05 -0600). That log line is local git evidence of a release commit, not proof of the GitHub release asset set. The asset set is recorded in preflight from `list_releases`.

G1 is not blocked.
