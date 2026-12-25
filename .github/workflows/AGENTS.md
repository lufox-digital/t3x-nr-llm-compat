<!-- SPDX-License-Identifier: GPL-2.0-or-later -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->
<!-- Managed by agent: keep sections & headings; edit content only. Last sync: 2026-08-19 -->

# AGENTS.md — .github/workflows/

## Overview

All jobs are thin callers of central reusable workflows (`netresearch/typo3-ci-workflows` for TYPO3-specific checks, `netresearch/.github` for org-wide ones). Keep it that way: no inline job logic beyond the `gate` aggregator and the `supersede` job in `checks.yml` (`supersede` cancels the Checks runs of earlier head commits of a pull request and is intentionally not in `gate.needs`).

## Workflow files

| File | Calls | Notes |
|------|-------|-------|
| `ci.yml` | `typo3-ci-workflows/ci.yml` | Matrix PHP 8.2–8.6 × TYPO3 `^13.4`/`^14.3`; functional tests on; `run-repo-checks` runs `composer ci:test:repo` (solver env) |
| `checks.yml` | security, betterleaks, zizmor, php-checks, codeql, scorecard, dependency-review + inline `gate` and `supersede` (not in `gate.needs`) | |
| `pr-quality.yml` | `lufox-digital/.github pr-quality.yml` | PR size check and auto-approval; also runs when a draft is marked ready for review |
| `harness-verify.yml` | `netresearch/.github script-check.yml` | Runs `Build/Scripts/verify-harness.sh`; exit 2 (warnings only) passes |
| `release.yml` | `typo3-ci-workflows/release-typo3-extension.yml` | |
| `auto-merge-deps.yml`, `labeler.yml`, `community.yml`, `check-template-drift.yml` | `netresearch/.github` reusables | |

## Common patterns

- `remove-dev-deps` removes `passionweb/ai-seo-helper` on the ^14.3 cells (it caps at TYPO3 ^13.4) and `nitsan/ns-t3ai` on the PHP 8.6 cells (it requires `nitsan/ns-license`, whose releases without a known advisory cap at PHP < 8.6). Where a package is removed, its tests self-skip and `Build/phpstan/phpstan-installed-dev-deps.php` (the `ci:test:php:phpstan` entry point) excludes the files that reference its classes.
- New dev dependency that not every matrix cell supports → extend `remove-dev-deps` in `ci.yml` in the same PR.
- openai-php/client up to 0.21.0 has the advisory PKSA-vsw1-c3px-5pp8, and Composer refuses to install it. ai-filemetadata 1.7.0 and 1.7.1 need such a client, so no cell pins 1.7.0. The descriptor unit tests check the contract of releases before 1.7.1; the bridge's own code path for them does not run in CI.
- typo3-solver up to 3.3.4 allows openai-php/client up to 0.20 only. `Tests/SolverEnvironment/composer.json` therefore installs the fixed 0.22.0 under the alias `0.20.1` (`0.22.0 as 0.20.1`). Remove that requirement once a typo3-solver release allows 0.22.
- A bridge with a code path for an older release of its package that the matrix no longer installs → when Composer permits a secure install, pin that release through `pin-packages` in the same PR.
- Coverage upload needs the `CODECOV_TOKEN` secret (passed to the reusable).

## Workflow conventions

- Reusables are pinned to `@main`; version pinning, harden-runner and checkout pins live centrally in the reusable repos.
- Default-deny permissions: `permissions: {}` at workflow level (ci.yml: `contents: read`); each job grants only what it needs.

## Security

- Never add repo secrets inline; pass them to reusables via the `secrets:` block.
- zizmor, CodeQL, Scorecard and betterleaks run from `checks.yml` — a new workflow must not weaken their triggers.

## Checklist

- [ ] Changing CI behavior? Update this file and the root `AGENTS.md` in the same commit (the harness drift check flags mismatches).
- [ ] Matrix change → sweep ALL version surfaces: `composer.json`, `ext_emconf.php`, README, this file.

## Examples

- `ci.yml` is the golden sample for calling a matrix reusable with per-dependency removal.

## When stuck

- The truth about what a job does lives in the central reusable: `netresearch/typo3-ci-workflows/.github/workflows/*.yml` and `netresearch/.github/.github/workflows/*.yml`.
