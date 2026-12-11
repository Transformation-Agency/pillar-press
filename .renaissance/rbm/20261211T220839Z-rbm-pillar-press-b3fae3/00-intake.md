# Intake — Transformation-Agency/pillar-press

- run_id: 20261211T220839Z-rbm-pillar-press-b3fae3
- skill: roman-bridge-method-bot 1.1.0
- skill pin: jedisherpa/renaissance-skills@a95caa2 (tree sha of `skills/roman-bridge-method-bot`: c101e2f695de230e291c3f4e3b4f29e741d855ab)
- dispatch sha256 prefix named by the operator: 9964141ec030
- package-digest check: UNKNOWN. No skill archive was downloaded. PROVENANCE.json at that pin records source_sha256 9ccd444f589703763015efd92e88af5fbfb77d3315c7f1653ac869801890faf2 for the v1.0.0 archive and adapted_version 1.1.0. SKILL.md metadata version is 1.1.0. The operator prefix was not recomputed.

## Request

- target: Transformation-Agency/pillar-press
- url: https://github.com/Transformation-Agency/pillar-press
- scope: repository root
- mode: sanctum (RBM default). The dispatch word "advance" is the Renaissance pipeline mode, not RBM full mode. Full mode was not requested and was not run.
- publish: pr-branch, draft pull request only
- publish_consent: yes, bounded by the cloud-agent contract in this dispatch: research documents on branch `renaissance/rbm/20261211T220839Z-rbm-pillar-press-b3`, paths `.renaissance/rbm/20261211T220839Z-rbm-pillar-press-b3fae3/` and `docs/renaissance/`. No merge, no deploy, no product-code edits, no issue, no discussion, no assignees.
- human gate: stop for Paul to review and revise the vision statement before Da Vinci. This agent does not attest.

## Deviations disclosed here

1. `ledger.py init` mints its own run id. A probe init was run and left only at `/tmp/rbm-ledger-base/20261211T221242337758Z-pillar-press-09b299d7`. The committed `run.json` uses the helper's keys with the dispatch run id `20261211T220839Z-rbm-pillar-press-b3fae3`. Later pages use `ledger.py add`. Seal and verify use `ledger.py`.
2. `inventory.py` refuses an output directory inside the source tree. Inventory was written to `/tmp/rbm-inventory-complete` and copied in with `ledger.py add`.
3. The default 4 MiB file cap returned exit 2 on `src-tauri/resources/whisper/models/ggml-tiny.en.bin` (75 MiB). A second invocation with `--max-file-bytes 83886080` exited 0. That second inventory is the canonical `02-inventory.*`. The partial fingerprint is recorded in G2 and is not claimed complete.
4. Authorized publication writes research files into this repository on a non-default branch. Product source, manifests, and CI were not edited.

## Not granted

Repair, dependency install, test execution, browser use, merge, deploy, messages, or ratification of the aim.
