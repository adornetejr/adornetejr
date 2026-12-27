# Plan: 2026-12-10-adornetejr-dependabot-alerts-and-updates-fixed-in-rel-0132

**Date:** 2026-12-10
**Supervision:** unsupervised (by rule 2026-12-17, confirm when it starts)
**Agent:** coder
**Branch:** release/2026-12-10-REL-0131-dependabot-bumps-all-repos (cut from dev; docs of this plan ride dev)
**Repo:** personal/adornetejr
**Priority:** medium
**Effort:** low
**Class:** T2
**Blocker:** PARKED: not RENAVE (founder 2026-12-13, "tudo renave vem primeiro", "apenas renave e core api + ui para ajudar no fluxo de renave", "se nao for renave coloque um parked"); was T2
**Flow:** none, dependency hygiene; no FR flow or screen changes
**Need:** founder 2026-12-10: "i want a release that will ingest all dependabot prs for all repos and fix all these proposed bumps"; "this releasse must fix all bumps and also all fixing version recomendatios due to cve's"; on CI pins: "update the pin, the pin is to help standardize".
**Approved:** founder 2026-12-10: "i want a release that will ingest all dependabot prs for all repos and fix all these proposed bumps"; "this releasse must fix all bumps and also all fixing version recomendatios due to cve's"; "update the pin, the pin is to help standardize".
**Release:** REL-0131
**Layers:** rfc-123
**Unblocks:** keeps the dependency baseline current and free of known CVEs (founder named every repo 2026-12-10)
**Premise:** none
**Status:** 2026-12-26 check: PARTIAL: requirements.txt has requests==2.33.0 (target met); workflow still actions/checkout@v6 and no .github/dependabot.yml.
**Module:** none, dependencies only

## Scope
- Dirs allowed: `requirements.txt`, `.github/workflows/generate-profile.yml`, `.github/dependabot.yml`
- Files forbidden: everything else (no source, content, page or design change; a UI that renders differently after a bump is reported, never redesigned)

## Objective
Fix every open Dependabot alert of `adornetejr` (1 open on 2026-12-10: medium 1) and every proposed bump, and move the workflow pins to the fleet standard (`actions/checkout@v7`, `actions/setup-node@v7`, node-version `'24'`, `docs/design/infra-conventions.md`). The only allowed row that is not taken is an alert with no patched release upstream (none today). The repo gets a `.github/dependabot.yml` (it had none, which is why no bump PR exists) so the next bumps arrive as PRs on `dev`. `requirements.txt` pins `requests==2.32.5`; the target is `requests==2.33.0`.

Alerts were read at plan start and again right before writing (`gh api repos/adornetejr/adornetejr/dependabot/alerts?state=open`); Dependabot alerts were turned on the same day and may still be populating, so M1 re-reads them and adds any new package to its table before the lockfile is regenerated. Open Dependabot PRs on 2026-12-10: none.

## Architecture
**Module:** none, dependencies only

- No component, route, API or data-flow change. Only manifests, the lockfile and workflow pins move.
- A bump that changes rendered output is reported in the commit message and the release document, never fixed by redesign.

## NFRs
- **Tier:** infra (profile README generator)
- **NFRs afetados:** nenhum além de manter o baseline de dependências sem CVE conhecido
- **Standard respeitado:** `mexp/docs/rfc-123-dependabot-cooldown-maturity-policy.md` (cooldown, grouping); CI pins `docs/design/infra-conventions.md`
- **NFR doc da feature (se existir):** nenhum — catálogo cobre
- **Independência de bridge (NFR-025):** não toca bridge

## Standards
- **RFC:** rfc-123 (Dependabot cooldown and grouping; the new `dependabot.yml` follows its shape, interval `monthly` as RFC-123 sets, `cooldown` keeps security PRs immediate)
- **FR:** none: dependency hygiene, no business rule
- **NFR:** none: no new quality attribute

## Summary of alerts
Open on 2026-12-10: 1 (medium 1), 1 packages. Rows: take now 1, take after a check 0, take and fix what breaks 0, no fix upstream 0.

## Bump table
Target = highest `first_patched_version` among the package's alerts (one target per major line when the lockfile holds two lines of the same package). Lockfile regenerated in Docker only: `docker run --rm -v "$(pwd)":/app -w /app node:24-alpine npm install --package-lock-only --legacy-peer-deps`; a transitive row is fixed by bumping its parent or an npm `overrides` entry in `package.json`, and the commit message names which.

| Package | Ecosystem | Manifest | Current | Target | Alerts fixed (ids) | PR | Kind | Recommendation | Check |
|---|---|---|---|---|---|---|---|---|---|
| requests | pip | `requirements.txt` | 2.32.5 | 2.33.0 | 1 (#1: CVE-2026-25645) | none open | minor | take now | lockfile diff only, build in Docker |

### Workflow pins (standard v7)
| Workflow | Line | Current | Target | Kind | Recommendation |
|---|---|---|---|---|---|
| `.github/workflows/generate-profile.yml` | 25 | `actions/checkout@v6` | `actions/checkout@v7` | major (runtime Node 24 for v7) | take now |

Other pins stay as they are (`actions/setup-python@v6`, `node:24-alpine`): the fleet pin file does not move them.

## Sequence
One commit per ecosystem on the release branch, pushed after each (no test suite run per commit; the release runs its checks once at the end).

### Milestone 1 — pip dependencies
1. Re-read alerts (command in the Objective) and add any new package to the table.
2. Edit `requirements.txt`: direct rows get the new range; transitive rows get the parent bump or an `overrides` entry. Regenerate the lockfile in Docker with the command above (never on the macOS host).
3. Run the checks named in the table rows marked "after a check" and "take and fix what breaks" in Docker (`python -m pip install -r requirements.txt && python -c "import requests, yaml, InquirerPy"` in a `python:3.12` container (the workflow's version)); a bump that breaks the build is reverted alone (failure suite) and its alert stays open with the reason.
4. Commit `deps(pip): fix Dependabot alerts of adornetejr (REL-0131)` with the plan trailer, push.

### Milestone 2 — github-actions
5. Move every `actions/checkout@v6` and `actions/setup-node@v6` in the pin table to `@v7`; node-version stays `'24'`. 
6. Commit `ci: checkout and setup-node pins to v7 in adornetejr (REL-0131)`, push.

### Milestone 3 — Dependabot configuration
7. Add `.github/dependabot.yml` (ecosystems the repo really has: pip `/`, github-actions `/`; monthly; target branch `dev`; cooldown and `minor-and-patch` group as in `mexp/mexp-dashboard/.github/dependabot.yml` on origin/dev).
8. Commit `ci: add dependabot.yml to adornetejr (REL-0131)`, push.

No Pages deploy involved.

### Proposed `.github/dependabot.yml`
```yaml
version: 2
updates:
  - package-ecosystem: "pip"
    directory: "/"
    target-branch: "dev"
    schedule:
      interval: "monthly"
    open-pull-requests-limit: 10
    cooldown:
      default-days: 14
    groups:
      minor-and-patch:
        applies-to: version-updates
        update-types:
          - "minor"
          - "patch"
  - package-ecosystem: "github-actions"
    directory: "/"
    target-branch: "dev"
    schedule:
      interval: "monthly"
    cooldown:
      default-days: 14
```

## Sequence diagrams
Not applicable: no runtime behaviour changes; the only flow is the release one (dependabot alerts, then release branch commits, then the `release` to `main` PR the founder merges).

## Design docs
| Doc | O quê muda (add / rewrite / prune) | Milestone | Por quê |
|---|---|---|---|
| `docs/design-vision.md` (if present) | none unless a bump changes a documented version | 1 | keeps stated versions true |

## Verification

### ✅ Success suite (happy path — tem que passar)
- [ ] After the release merges, `gh api "repos/adornetejr/adornetejr/dependabot/alerts?state=open&per_page=100" --jq '.[].dependency.package.name'` returns only rows marked "no fix upstream" (none expected today).
- [ ] `python -m pip install -r requirements.txt && python -c "import requests, yaml, InquirerPy"` in a `python:3.12` container (the workflow's version) passes in Docker on the release branch; lint and format checks of the touched files pass locally before each push.
- [ ] Lockfile diff contains only the packages of the table and their transitive resolution; `git diff --stat` shows no file outside the allowed dirs.
- [ ] `.github/dependabot.yml` parses (GitHub shows no error in the Dependabot tab) and lists exactly the ecosystems present in the repo.
- [ ] Every workflow in the pin table reads `@v7` for checkout and setup-node.

### ❌ Failure / negative suite (tem que falhar/ser rejeitado)
- [ ] A bump that breaks build or lint is reverted alone (its own `git revert`) and its alert stays open with the reason written in the Status line.
- [ ] A transitive package that no parent bump or `overrides` entry can move is listed with the reason, never silently skipped.
- [ ] No source, content or style file changes (diff outside the allowed dirs fails the review).
- [ ] Rollback works: reverting the three commits returns manifests, lockfile and workflows to the pre-release state and the build passes again.

## Live checks
nenhum (dependencies only; the `generate-profile.yml` runs on its own schedule after the merge and is read, not dispatched)

## Out of Scope
- Any source, content, design or copy change; the UI that renders differently after a bump is reported only.
- Changing `pyyaml` or `InquirerPy` pins (no alert, no proposed bump).
- The `mexp` repos (their own REL-0131 plans) and `mexp-bridge-whatsapp` v1 (decommissioned) and anything under `external/`.

## Refinement 2026-12-24
First step: re-read the open pull requests and alerts of the repository (the table above is from 2026-12-10). One repository per subagent, in slices of at most 1 h (packages and lock file; then workflows). A major that removes no CVE stays out with the reason written here (assumes question 7); a database image is never bumped. No browser step in the middle: the proof is the build and Verify at the release cut; the page look is the founder's review at the end and stays as a live check. No screen is changed on purpose and no API counterpart is needed.

## Rollback
- Milestone 1: `git revert <sha of the pip commit>` restores manifests and lockfile; re-run the Docker build.
- Milestone 2: `git revert <sha of the pins commit>` restores `@v6` pins.
- Milestone 3: `git revert <sha of the dependabot.yml commit>` (or delete `.github/dependabot.yml`) stops the update PRs; alerts keep being listed by GitHub.
- A single bump inside Milestone 1 is undone by putting its old range back in `package.json`/`requirements.txt` and regenerating the lockfile with the Docker command.

## Docs cleanup
- Update `README.md` / `docs/` only where a stated version changed; move this plan to `docs/history/` when the release merges (`fleet.py archive-done`).

## Ship Checklist (antes de mover este plano pra `docs/history/`)
- [ ] Standards: rfc-123 still describes the Dependabot shape used (re-read its current text before the move).
- [ ] No drift in `docs/design/` caused by the bumps.
- [ ] `grep -rn "2026-12-10-adornetejr-dependabot-alerts-and-updates-fixed-in-rel-0132"` in the repo and `mexp/docs/releases/REL-0131-*` shows no line still calling the plan open.

Added 2026-12-27 (founder, relayed by the orchestrator thread, 10:14): this dependency work is its own dedicated release (Dependabot, CVE and version bumps) and is done when there is time; documents only now, no upgrade is implemented. Open Dependabot alerts today in this repository: none open.
