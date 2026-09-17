# Scaleway deployment test

Since September 2026 LocalChat has a second job: it is the **test application for
deploying to Scaleway**, a European sovereign cloud provider. The point is not to run
LocalChat in the cloud — it is a single-node appliance by design, and stays one. The
point is to find out, with a real application rather than a hello-world, **how the
platform works and whether a full deployment automation can be built easily.**

LocalChat is a good candidate for that because it is awkward in the ways a real
application is: a 6.6 GB distroless image, PostgreSQL with an extension (pgvector) that
not every managed offering supports, a model server that wants a GPU, migrations that
run at boot, and a rate limiter that needs to know who the real client is behind an
edge proxy. A stack that lifts LocalChat cleanly can lift most things.

***

## What the test looks like

**Deploy, verify, destroy.** Nothing is meant to stay up. Each run builds the whole
stack from scripts, proves it works end to end — sign in, ingest a document, retrieve it
by a query that shares no words with it — and tears it down again. The first complete
run cost €0.13.

**Phases 0 to 4 are done and scripted.** Every phase was first done by hand in the
console, then written as an idempotent script from what the manual run actually did:

| Phase | What | Script |
|---|---|---|
| 1 | Project, Serverless SQL Database (pgvector), project-scoped IAM identity | `provision.sh` |
| 2 | Container namespace and the app container, from a pinned image tag | `deploy_container.sh` |
| 3 | The gate: health, login, version, ingest, semantic retrieval | `verify_deployment.py` |
| 4 | Private network, security group, Ollama on a CPU instance | `deploy_embeddings.sh` |
| — | Budget, alert and webhook — the cost guardrail | `bootstrap_billing_alert.sh` |
| — | The kill switch: everything billable, most expensive first | `panic_teardown.sh` |

Each script's decisions have a unit test against a recording `scw` shim, so the
deployment logic is under the same CI as the application. **Phase 5, the GPU, is the
one open decision** — a CPU instance stands in for it, and everything built around the
CPU box is what the GPU step will reuse.

***

## What has been learned so far

- **Automation is buildable, and most of it is built.** Terraform resources exist for
  everything in the stack except billing (budgets and alerts have no Terraform resource
  — a platform gap). No Terraform is committed yet, on purpose: the rule is deploy once
  by hand, then write the automation from what actually worked, because untested
  infrastructure code beside a warning is the weakest guard there is.
- **The platform makes some decisions for you.** pgvector is on Serverless SQL Database
  and not on Managed PostgreSQL; Serverless SQL Database's pooler drops a session-level
  `SET` at the transaction boundary, so a tuning the app relied on had to be read back
  and warned about; the edge does not sanitise `X-Forwarded-For`,
  so rate limiting is degraded and that is recorded as an accepted decision rather than
  hidden.
- **Cost is the design constraint, not performance.** There is no hard spend cap on the
  platform, so the guardrail is a budget alert plus a kill switch that deletes rather
  than stops — a stopped instance still bills for its volume. An explicit `max_cpu` on
  the database exists because the Terraform default is the platform ceiling.
- **The stack is ephemeral; the record is not.** Because nothing in the account is
  evidence after a teardown, every session is logged in the repository, with what it
  found that the plan did not predict and what it cost. A deployment was once found
  still running two days after it was believed gone; that is in the log too.
- **Secrets have their own rules.** No secret value ever appears in the log or the
  scripts' output; incidents are recorded by what happened, not by what leaked.

***

## Where the detail is

Everything above is a summary. The living documents are in the repository:

| | |
|---|---|
| [DEPLOYMENT_SCALEWAY.md](https://github.com/jwvanderstam/LocalChat/blob/main/docs/DEPLOYMENT_SCALEWAY.md) | the plan: service mapping, the decisions register, costs, Terraform coverage, and the list of every claim still unverified with the check that settles it |
| [DEPLOYMENT_LOG.md](https://github.com/jwvanderstam/LocalChat/blob/main/docs/DEPLOYMENT_LOG.md) | one entry per session — what was done, what surprised, what it cost |
| [COST_KILL_SWITCH.md](https://github.com/jwvanderstam/LocalChat/blob/main/docs/COST_KILL_SWITCH.md) | the emergency brake, and why it deletes rather than stops |
| [scripts/scaleway/](https://github.com/jwvanderstam/LocalChat/tree/main/scripts/scaleway) | the scripts, with their tests under `tests/unit/` |
| [atospoc.solbyco.nl](https://atospoc.solbyco.nl) | the public landing page — a permanently reachable summary that outlives each stack, carrying no identifiers |
