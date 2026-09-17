# LocalChat

LocalChat is a local‑first chat application focused on one thing: giving you a **sovereign** chatbot that you fully control, running on your own hardware, using free and open models to reason over your own documents.

***

## Why this project exists

This project started as a way to brush 20 years of rust off my coding experience.  
It is mostly meant as a learning journey into modern techniques, tools, and best practices, while building something that is actually useful in day‑to‑day work.

Along the way, the goal evolved from “just experiment with code” to “build a serious, maintainable local RAG stack” with production‑style patterns: typed Python, tests, CI, modular architecture, and a clear security story.

***

## What it is, and what it is not

LocalChat is a **single-node, self-hosted RAG appliance for a small team** (25 users or
fewer). Multi-tenant SaaS and horizontal scaling are explicitly out of scope — that is a
recorded decision, not an omission, and it is what makes the in-process state model
legitimate architecture rather than a latent bug. See
[ADR-1](https://github.com/jwvanderstam/LocalChat/blob/main/docs/ADR.md).

The honest label is **"production-patterned", not "production-ready"**: the patterns a
production system needs are in place — fail-closed boot, authorisation by default, soft
delete on every referenced record, migrations executed in CI, a proven restore — and the
remaining work to earn the stronger claim is written down rather than assumed.

***

## Core idea: a sovereign RAG chatbot

The key purpose of LocalChat is to create a sovereign chatbot that can:

- Run locally, without depending on proprietary cloud AI services.  
- Use freely available LLMs (via tools like Ollama) to answer questions.  
- Perform Retrieval‑Augmented Generation (RAG) over your own documents.  
- Keep your data under your control, in your own database and file system.

Instead of sending your data to someone else’s server, LocalChat ingests and indexes your documents locally, then uses a local model to answer questions grounded in that private knowledge.

***

## What LocalChat aims to provide

- A modern, modular reference implementation of a local RAG stack.  
- A playground to explore hybrid search (vector + BM25), chunking strategies, caching, and prompt design.  
- A practical tool you can actually use to query PDFs, knowledge bases, and other files on your machine.  
- A platform to learn from and extend: swap models, tweak retrieval, add tools, and adapt it to your own workflows.

If you are interested in modern Python, RAG architectures, or building fully local AI assistants, this repository is both a learning resource and a solid starting point for your own sovereign chatbot.

***

## How this has evolved

What started as a way to knock the rust off old coding habits grew into something with real shape: FastAPI replaced an early Flask prototype, a Clark-Wilson-style soft-delete pattern now covers every table that matters, a plugin contract keeps extensions from leaking into the core, and an agentic layer — query planning, multi-model routing, GraphRAG, live connectors — sits on top of the original RAG loop.

None of it happened in a straight line. A "v1.0, all phases complete" milestone was replaced within days once it was clear a RAG chatbot and an *agentic* one are different products. The Flask→FastAPI migration left stale references in the docs for weeks after the code had moved on. And a mutation-testing audit later found that test-writing sessions framed around hitting a coverage percentage had produced tests that ran the code without actually checking it behaved correctly.

None of these were fatal — each became a lesson that's written down instead of repeated: prove a risky change once on the highest-stakes case before rolling it out everywhere, don't trust a metric as a stand-in for what it's supposed to measure, and keep documentation close enough to the code that drift gets caught by a mechanism, not a memory. Full write-up, commit by commit: [`docs/LESSONS_LEARNED.md`](https://github.com/jwvanderstam/LocalChat/blob/main/docs/LESSONS_LEARNED.md).


Feel free to contribute via the [improvement feedback form](https://github.com/jwvanderstam/LocalChat/issues/new?template=improvement.md), and keep track of releases via [CHANGELOG.md](https://github.com/jwvanderstam/LocalChat/blob/main/CHANGELOG.md)

***

## A second job: a deployment test bed

Since September 2026 LocalChat is also the **test application for deploying to
Scaleway**, a European sovereign cloud provider — to see how the platform works with a
real application rather than a hello-world, and whether a full deployment automation can
be built easily. Phases 0 to 4 are done and scripted; each run deploys, verifies end to
end and tears down (the first cost €0.13). The GPU is the one open decision. See
[Scaleway deployment test](Scaleway-Deployment-Test), and the living documents it
points at.

***

## Where things stand

This wiki is a front door, not a status board — a separate page describing the code drifts
away from it, which is exactly what happened here between March and August 2026. The
living documents live in the repository, next to the code they describe, where the same
review that changes the code changes them:

| | |
|---|---|
| [ROADMAP](https://github.com/jwvanderstam/LocalChat/blob/main/docs/ROADMAP.md) | what is planned, in progress and done, ticket by ticket |
| [PRODUCTION_PLAN](https://github.com/jwvanderstam/LocalChat/blob/main/docs/PRODUCTION_PLAN.md) | the hardening track and the eight exit criteria that gate feature work |
| [LESSONS_LEARNED](https://github.com/jwvanderstam/LocalChat/blob/main/docs/LESSONS_LEARNED.md) | what went wrong, chronologically, and what changed as a result |
| [docs/](https://github.com/jwvanderstam/LocalChat/tree/main/docs) | configuration, deployment, operations, schema, permissions |
| [DEPLOYMENT_SCALEWAY](https://github.com/jwvanderstam/LocalChat/blob/main/docs/DEPLOYMENT_SCALEWAY.md) | the Scaleway test stack: decisions, costs, what is scripted, what is still unverified |

The two assessment pages in this wiki are dated snapshots of how the project looked at a
moment, kept for the record. Neither describes the current codebase.
