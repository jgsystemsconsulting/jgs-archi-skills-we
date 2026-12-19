<!-- Copyright (c) 2026 JG Systems Consulting Ltd. Source: https://github.com/jgsystemsconsulting/jgs-archi-skills-we. See LICENSE. -->
<!-- SPDX-License-Identifier: MPL-2.0 -->

# Changelog

Single-source history for jgs-archi-skills-we. Tags are three-component semver
(`vMAJOR.MINOR.PATCH`).

## [Unreleased]

## [0.3.0] - 2026-12-18

- Re-laid out `Motivation Overview` in Moorfield Range (`models/moorfield-range.archimate`) and Hatherley As-Is (`models/hatherley-plate.archimate`) to `excellent` (`0` crossings, `0` overlaps).
- Added Hatherley As-Is QA and docs-coverage JSON parity (`docs/runs/job-05-qa.json`, `docs/runs/job-05-docs-coverage.json`).
- Added companion Hatherley Target and Migration model (`models/hatherley-plate-target.archimate`, seed `models/hatherley-plate-target.seed.archimate`), 7 views covering all 12 specialists, exported PNGs (`docs/runs/target/`), and sequenced prompts (`prompts/target/`).
- Added documented brownfield change replay (`prompts/target/02-brownfield-replay.md`, `docs/runs/target/brownfield-*`) demonstrating Plan Gate refusal, `nl_change_impact.py` impact analysis, and safe in-place refactor.
- Cleared stale `Empty at v1 ship` / `Empty body at v1 ship` notes in `defects/log.md`, `prompts/record.md`, and `prompts/moorfield/record.md` (`b-05`).
- Unified `prompts/README.md` and `prompts/moorfield/README.md` paste wording to reference a generic coding agent (`b-16`).
- Extended `scripts/check_release.py` and `.github/workflows/validate.yml` with Moorfield PNGs, Target model/seed/PNG/prompt checks, and `b-20` version-locus gates.

## [0.2.0] - 2026-09-25

Public surface cut. The repo is public, the landing page is live, and the release gate checks product content.

- README states the three-repo split: Bridge, skill pack, this evidence checkout.
- Repository flipped public. Landing page live at
  https://jgsystemsconsulting.github.io/jgs-archi-skills-we/ with the five
  Hatherley views, the Moorfield range, install, and the replay first-run.
- Pages site aligned to the JGS family standard, favicon included.
- Branch protection on `master`: pull request plus the `integrity` check.
- Replay-loop diagram added to `docs/how-to-run.md`.
- Release gate hardened: product-content checks (ArchiMate models and views)
  and identical checks in local `scripts/check_release.py` and CI `validate.yml`.
- Site version gate: `docs/index.html` JSON-LD, masthead, and footer versions
  must equal `RELEASE-INFO.txt`.

## [0.1.0] - 2026-09-08

First worked-example cut. Two fictional SOAM runs in Archi.

- Hatherley Plate Ltd: mill as-is plus CRM visibility. Five views.
- Hawker Range Systems Ltd (Moorfield Range): training UAS as-is. Five views.
  Air-vehicle SysML stays off the canvas.
- Sequenced `/archi-orchestrator` pastes, view plans, specialist results, named
  view PNGs, empty seed models plus saved working models.
- Operator lessons: open a view before first mutate; restart MCP on UI-thread
  fail; File, Save after every passed job.
