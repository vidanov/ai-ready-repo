# Changelog

Curated at tagged releases, as [ADR-PROC-001](docs/adr/ADR-PROC-001-changelog-at-releases.md)
describes. Between releases, `git log --oneline` is the record. PR numbers link to
`https://github.com/vidanov/ai-ready-repo/pull/<number>`.

## v0.1.0 (first tagged release)

Covers PRs #1 to #90, 2026-08-28 to 2026-12-01. The version matches
`pyproject.toml`. It is below 1.0 because the repository is a template with a
research-heavy verification layer, and several interfaces below are still moving.

### Who should re-clone

If you forked before this tag, compare these first:

- The reusable code moved from `scripts/` into the `ai_ready` package
  (`src/ai_ready/`: adoption, audit, verification) with an `ai-ready` command
  (#55). The `src/ai_ready_repo/` package is now only the worked example
  (`Order` domain). Scripts you called by path may have moved.
- `make verify` no longer runs the drills. `make verify-all` runs `verify` plus
  every drill (#86).
- The audit reports `configured`, `missing` and `unknown` as a breakdown, and the
  score is a range when any check is unknown (#66, #71, #74). A single fraction
  from an older audit is not comparable.
- Backlog items moved from `CONTRIBUTING.md` to `docs/backlog.md`. The README
  badges (open items, fixtures, ecosystems) are recomputed by
  `scripts/sync_readme_badges.py` and checked in CI (#44).
- Python 3.14 is the pinned version. `pytest` is 9.0.3 because 8.4.2 carries
  CVE-2025-71176 (#32).

### Added

- **Template and toolchain.** Three-layer example (domain, application,
  infrastructure) with import-linter contracts, ruff, strict mypy, a coverage
  floor, `make bootstrap` and `make verify` (#1 to #4, #12).
- **ADRs with firing and retirement conditions**, and `scripts/validate_adrs.py`
  (#4, #22).
- **Drills that prove a gate can reject.** Import boundary and permission drills,
  transition guard, dead config, deny catalog (golden-file lock), reason swap,
  measurement-invalid, verifier isolation, reachability coupling, semantic drift,
  and CI coverage. They run in CI as non-gating steps, one per drill (#4, #12, #25,
  #37, #39, #42, #45, #77, #88).
- **Verification outside the candidate's write path.** `verify-tamperproof` and
  `verify-from-git` run checks from a copy the working tree cannot edit (#5, #39,
  #44). `copy_stamp` and `cross_copy_check` record which copy ran (#79).
- **Eval runner.** Task YAML, baseline with a 5% regression gate, origin and
  reason assertions, scope checks, a single `EvalReceipt` result shape, a
  `measurement_invalid` verdict for a check that could not run, coverage floors and
  `required_axes` (#13, #20, #42, #43, #47, #48). Efficiency measured per task
  (#40, #41).
- **Referent-liveness gate 3**, an external witness for its freshness stamp, a
  witness-boundary comparison, and `SEMANTIC_DRIFT` detection from content
  fingerprints (#52, #54, #57, #88).
- **Falsifier registry.** A generic dead-guard falsifier, portable specs written as
  data, and content-addressed custody for specs (#58, #59, #60).
- **Re-coupling harness** with a frozen verifier arm and a dated ledger (#78).
- **Adoption and audit tools.** `adopt.py` and then `ai-ready adopt` detect the
  stack and write an additive plan (#31, #55). The audit runs 20 checks and ships
  as a reusable GitHub Action (#21, #66, #74).
- **Guard-reachability check** (#75).
- **Tool bridges** for Cursor, Claude Code, Copilot, Aider, Gemini, Windsurf and
  Kiro (#19, #29). `llms.txt` and scoped Cursor rules (#21).
- **CI.** CI, fresh-clone, daily evaluation, security (dependency review and
  gitleaks) and CodeQL workflows, with least-privilege permissions (#49, #62).
- **Ecosystem scaffolds** for CDK TypeScript and Terraform. They do not have CI yet
  (backlog #026) (#16).
- **Docs.** Fixture and failure catalogs, a plain-language guide with a glossary
  of coined terms, and a backlog of recorded gaps (#5, #28, #36, #87).

### Changed

- README reframed around productivity and cost, with badges scoped to what they
  measure (#33, #75, #76).
- Fixtures split into runnable drills and a research catalog (#28).
- The trusted-prior check fails closed when the prior is broken (#63).
- Marker-set checks in the audit return `unknown`, not `missing`, on a non-match
  (#71).

### Removed

- `docs/MISSION.md`, whose collaboration narrative could not be checked from the
  repository (added in #14, removed in #32).

### Fixed

- `verify-tamperproof` crashed on every run since it was written (#32).
- `drill-verifier-isolation` failed on collection after a new test landed (#44).
- Eval tests depended on the ambient git diff (#51).
- Two verification gaps: a dead verify command and flat-layout coverage (#61).
- `adopt.py` crashed on Python 3.9 (#32).
- A lint error left `main` red; fixed with an integration test for the deliver
  workflow (#72).
- Presence-versus-behaviour figure withdrawn after it did not reproduce, then
  corrected (#82, #83).

### Known gaps at this tag

The open items are in [docs/backlog.md](docs/backlog.md). The ones that affect a
reader of this release:

- `scripts/` is only partly under types and tests (#023). The example and the
  toolkit are not fully separated (#028).
- The tamper-proof copy resists uncommitted edits, not a weakened test committed to
  `HEAD` (#030, #008).
- The CDK TypeScript and Terraform scaffolds have no CI (#026).
- Items #035 to #048 are hypotheses recorded from public discussion. They are not
  scheduled and have no code.
