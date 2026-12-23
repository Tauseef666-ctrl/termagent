# Good First Issues

Small, self-contained starter tasks grounded in the current repository. Each can be
verified from files in this tree — no runtime rewrite required.

---

## 1. Add a pull-request CI workflow for build and focused tests

**Where:** `.github/workflows/` (currently only `deploy-pages.yml` and `release.yml`)

**Why:** There is no workflow that runs on `pull_request`. Release checks only run on
tags (`release.yml` builds production TypeScript and runs
`tests/phase13n-j-release.test.mjs`), so a PR gets no automated build or test signal.
The contribution contract in `docs/COLLABORATION-STARTERS.md` §5 already defines the
expected evidence: `npm run build`, focused test files, and `npm pack --dry-run`.

**Acceptance criteria:**

- Add a workflow triggered on `pull_request` (and optionally `push` to `main`) using
  Node 22 (`actions/setup-node`), `npm ci`, `npm run build`, and focused tests
  (avoid a single aggregate `npm test` run — see `docs/COLLABORATION-STARTERS.md` §5
  and the timeout note in `TODO.md`).
- Include `npm pack --dry-run` as a packaging check.
- Pin permissions to `contents: read` and do not use secrets.
- Document the workflow in `CONTRIBUTING.md`.

---

## 2. Pin the Node.js version for local development

**Where:** repository root (no `.nvmrc` or `.node-version`), `package.json` (`engines.node: ">=22"`)

**Why:** The README, `package.json` `engines`, and `docs/COLLABORATION-STARTERS.md` all
require Node.js 22 or newer, but nothing tells version managers which release to use.

**Acceptance criteria:**

- Add `.nvmrc` (or `.node-version`) with `22`.
- Mention it in `CONTRIBUTING.md` setup steps (`nvm use` or equivalent) while keeping
  the existing `engines` field unchanged.
- Do not add native dependencies or alter install commands in `README.md`
  (`npm install -g @whoops-1/termagent` must stay the documented global install).

---

## 3. Add issue and pull-request templates

**Where:** `.github/` (currently contains only `workflows/`)

**Why:** Issues are part of the contribution loop for this fork, but there are no
templates guiding reporters to include Node/platform details or contributors to follow
the evidence rules in `CONTRIBUTING.md` and `docs/COLLABORATION-STARTERS.md`.

**Acceptance criteria:**

- Add `.github/ISSUE_TEMPLATE/bug_report.yml` with fields for Node version, platform
  (Linux/Termux/Android/Windows), install method, and reproduction steps.
- Add `.github/PULL_REQUEST_TEMPLATE.md` prompting for the changed scope, commands run
  (`npm run build`, focused tests, `npm pack --dry-run`), and recorded evidence.
- Keep templates short and consistent with the status vocabulary in
  `docs/COLLABORATION-STARTERS.md` §4.

---

## 4. Add a deterministic sharded test script for the full suite

**Where:** `package.json` (`"test": "node --test --test-concurrency=1 tests/*.test.mjs"`), `tests/` (100+ test files)

**Why:** The single-process aggregate run is documented as timing out
(`TODO.md`, Phase 14H notes: the 180-second run produced no final TAP summary), while
focused runs and batched runs pass. Contributors currently have to assemble batches by
hand.

**Acceptance criteria:**

- Add a script (for example `test:all`) that runs the test files in deterministic
  batches or shards and fails if any file fails, without changing the existing `test`
  script semantics.
- Use only Node.js built-ins and POSIX-compatible shell tooling so it still works in
  Termux.
- Document usage in `CONTRIBUTING.md` under testing.

---

## 5. Show the responsive Web View captures in the README

**Where:** `README.md`, `phase14d-shots/` (`14d-mobile.png`, `14d-tablet.png`)

**Why:** The README now shows the desktop Web View and the terminal UI, but the repo
already contains real mobile and tablet captures of the same Web View that are not
referenced anywhere in the docs.

**Acceptance criteria:**

- Add a short responsive-gallery section or sentence with the existing mobile/tablet
  images under `phase14d-shots/` (keep the desktop capture as the primary image).
- Use descriptive alt text and relative paths; do not duplicate images into `docs/`.
- Do not add unverified layout claims beyond what is visible in the captures.

---

_Maintainers: apply the `good first issue` label when opening these; link the cited
files in the issue body so contributors can start without guessing._
