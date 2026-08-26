# August 2026: From Coverage to Confidence

> **Dated snapshot — 8-19 August 2026. Its figures have since moved.**
>
> The test and coverage numbers below (2,693 collected, 2,579 fast, 79.7%) were accurate
> when written. As of 26 August 2026 the suite is **2,993 collected, 2,894 in the fast
> suite, 80.7% coverage**, and several things this page describes as recent are now
> several sprints back. The current state lives in
> [ROADMAP](https://github.com/jwvanderstam/LocalChat/blob/main/docs/ROADMAP.md) and
> [PRODUCTION_PLAN](https://github.com/jwvanderstam/LocalChat/blob/main/docs/PRODUCTION_PLAN.md).
>
> Its framing of "production-ready" also predates
> [ADR-1](https://github.com/jwvanderstam/LocalChat/blob/main/docs/ADR.md), which retired
> that claim in favour of "production-patterned, hardening toward v3.0".

*Synthesis based on the README and commit history (Aug 8-19, 2026) — not official project copy, so read the framing as one outside read on where things stand.*

Since the March assessment, the biggest shift isn't a new feature — it's what "done" means. The March report measured code health mostly by presence: type hints, ~1,000 tests, 79% coverage, SonarCloud clean. The last two weeks attacked a harder question: do the tests that exist actually catch bugs?

## Test quality over test quantity (the "TQ" series, #260-269)

A mutation-testing audit found that coverage-percentage-driven test writing had produced tests that execute code without checking its behavior — the same failure mode already flagged in the "Lessons learned" write-up on the Home page. The response: delete remaining RBAC bypasses in tests and authenticate for real (TQ-1b), run ingest to ask to cite against a real Postgres in CI instead of mocks (TQ-2), kill surviving mutants in auth/scoping paths (TQ-3), assert the Alembic migration chain applies and re-applies cleanly (TQ-5b), and drive the golden path through a real browser (TQ-4). A nightly mutation gate is now wired into CI, and a failing gate reports which mutants survived rather than just failing silently.

Net effect: test count grew to 2,693 (2,579 in the fast suite, ~11 min, 79.7% coverage) — coverage held roughly flat while the suite nearly tripled, consistent with "we stopped writing tests to move a number."

## Security response (CodeQL, #283-285)

A CodeQL round surfaced findings that were fixed directly rather than suppressed: the shared log sanitizer was hardened, and error paths were changed to stop returning raw exception text, aligning with the "fixed messages, never exception text" API contract already documented in the README. requirements.txt was pinned to a fully resolved set, and a Python 3.12 pinning trap was documented so it isn't rediscovered.

## Infra correctness (#279-280)

Two silent-failure classes were closed: an Ollama liveness-check thread that polled forever without stopping, and .env values that looked like they configured the Docker stack but were silently overridden by docker-compose.yml's environment: block. Both are the kind of bug that works fine in dev and misleads someone in production.

## What's next

The most recent commit (Aug 19) adds a Scaleway test-stack deployment plan. Read alongside the README's framing — "production-patterned, not production-ready... being hardened against the exit criteria in the production plan" — this looks like the project is moving from internal hardening toward an actual staged deployment trial, which would be the next milestone worth a dedicated wiki entry once it happens.