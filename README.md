# Constantin Jais — Libre AI control plane

[![Spec contracts](https://github.com/constantin-jais/constantin-jais/actions/workflows/spec-contracts.yml/badge.svg?branch=main)](https://github.com/constantin-jais/constantin-jais/actions/workflows/spec-contracts.yml)

Building resilient Rust and TypeScript systems for trustworthy AI, sovereign tooling, and auditable automation.

## Where the product truth lives

Since ADR-0020 (2026-07-28, hub archived 2026-07-30), Libre AI product truth is split across two separated authorities, both multi-repository by design: **[`libre-ai/project-governance`](https://github.com/libre-ai/project-governance)** — doctrine, invariants, ADRs, LEXICON, the ecosystem index, the `project.v1` card schema, and the cross-repo fleet gates — and **[`libre-ai/schemas-and-contracts`](https://github.com/libre-ai/schemas-and-contracts)** — the canonical contract authorities (schemas, vectors, catalog, compatibility policy) and the Specification Lock. Each repository's own state (maturity, exposure, evidence) lives in its `project.v1.yaml` card, aggregated by the fleet gates of `project-governance`. **[`libre-ai/libre-ai`](https://github.com/libre-ai/libre-ai)** is the archived hub the constellation was rebuilt from: read-only, kept for history plus [`ecosystem/migration-index.v1.yaml`](https://github.com/libre-ai/libre-ai/blob/main/ecosystem/migration-index.v1.yaml) (every migrated path to its destination) and [`ecosystem/FORGOTTEN.yaml`](https://github.com/libre-ai/libre-ai/blob/main/ecosystem/FORGOTTEN.yaml) (deliberately retired paths).

## Personal account or organization

Owner decision of 2026-12-29, proposed as doctrine and not yet merged there: a repository belongs to the [`libre-ai`](https://github.com/libre-ai) organization when it is meant for people other than its author, and it then accepts the fleet rules (license, security channel, review, project card). A repository made for its author alone lives under this account, with no commitment to anyone. The organization never depends on a repository of this account; the reverse is allowed, as for any third party. Visibility is a separate matter: private first, public by decision.

Under that criterion, `pi-harness-challenger` and `square-control` moved from the organization to this account on 2026-12-29.

## What this repository is

This repository is the **control plane** of the Libre AI forge (control-plane ADR 0047). It governs how work is decided, not what products do:

- forge doctrine ADRs (`ecosystem/specs/shared/adrs/`)
- cross-project decision log and shared design studies
- decompositions of external systems used as inspiration inputs
- input manifests for future specification locks (e.g. orchestrator)

It is not a product runtime, and it contains no product specifications: those live in the `contracts` repository under its Specification Lock, with forge doctrine bounded by `governance`'s invariants register ([`docs/decisions/INVARIANTS.md`](https://github.com/libre-ai/governance/blob/main/docs/decisions/INVARIANTS.md)).

## Product portfolio

This page no longer lists products: a list kept here goes stale. The portfolio is the file [`ecosystem/portfolio.v1.json`](https://github.com/libre-ai/project-governance/blob/HEAD/ecosystem/portfolio.v1.json) of `project-governance`, and the catalogue is the [organization profile](https://github.com/libre-ai). No product has a published release yet.

## Historical topology (frozen)

The pre-constellation strata (legacy product specifications, fleet cockpits, maturity ladders) are preserved in Git history under the archive tag [`archive/pre-constellation-2026-07-19`](https://github.com/constantin-jais/constantin-jais/tree/archive/pre-constellation-2026-07-19). `main` carries only the current truth (ADR-0009, wave 0).

## Operating principles

Security > Quality > Performance > Completeness, with sovereignty, privacy, and license compatibility as release gates. Licensing policy: differentiated EUPL / Apache-2.0 / CC BY with DCO and REUSE compliance ([monorepo ADR-0004](https://github.com/libre-ai/libre-ai/blob/main/docs/adr/0004-licensing-governance.md)).
