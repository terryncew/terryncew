# Terrynce White

**Change the AI. Keep the work.**

OpenLine is an open-source ecosystem for building with interchangeable AI while retaining ownership of work, evidence and delegated authority. Its public tools let people run local applications, preserve accepted project checkpoints, exchange independently checkable research artifacts, and put consequential agent actions under the receiving system's control.

Receiver-owned authorization: the system receiving an agent's request decides what the agent may do, not the agent's vendor. OpenLine carries the owner's authority to the receiver and records the receiver's decision with signed receipts.

## Research and publications

**[Public research index (living bibliography)](RESEARCH.md)** — Public papers, research, prototypes, applications and software. [Machine-readable research index](research-index.json).

**New companion preprints (December 24, 2026):** [Architectural Priority in Accountable AI Systems](https://doi.org/10.5281/zenodo.25616233) documents the bounded technical chronology; [The Architecture of Accountability](https://doi.org/10.5281/zenodo.25616281) connects the research to institutional power and sovereign intelligence. Both include inspectable public evidence packages.

Reading [The Mathematics of Being Ignored](https://terrynce.substack.com/p/the-mathematics-of-being-ignored)? Here is the [reproducible chip-package design investigation](https://github.com/terryncew/openline-genie/blob/main/research/chip-packaging/README.md), the [matched computational comparison](https://github.com/terryncew/openline-genie/blob/main/research/chip-packaging/REPRODUCE.md#stage-1--tournament-ablation), and [The Mathematics of Bias](https://doi.org/10.5281/zenodo.25250499).

## Start here

- **[Genie](https://github.com/terryncew/openline-genie)** — seven local applications and a custom app builder.
- **[Living Projects](https://github.com/terryncew/openline-living-projects)** — preserve accepted work and continue after replacing a worker.
- **[Independent Frontier Stack](https://github.com/terryncew/openline-independent-frontier-stack)** — signed research exchange and receiver-side verification.
- **[World](https://github.com/terryncew/openline-world)** — collaborative research and agent work in a local developer preview.
- **[Connect](https://github.com/terryncew/openline-connect)** — receiver-owned execution and verifiable local outcomes.
- **[Bureau](https://github.com/terryncew/openline-bureau)** — inspectable consequence and evidence records.
- **[Exchange](https://github.com/terryncew/openline-exchange)** — receipt listings with explicit rights and off-platform purchase requests.
- **[Wallet](https://github.com/terryncew/openline-wallet)** — portable mandates, revocations and verified authority history.

These are distinct public tools and reference implementations, not a claim of a fully integrated, production-qualified service. Each repository documents its own evidence, scope and limits.

## The stack

**Receiver gates** — the enforcement points.
- [openline-receipt-gate](https://github.com/terryncew/openline-receipt-gate): one-line gate in front of risky calls; mandate profiles, decision receipts.
- [openline-airlock](https://github.com/terryncew/openline-airlock): holding area; risky actions wait until the receiving system decides. Bring-your-own-agent adapters.
- [openline-lite](https://github.com/terryncew/openline-lite): small verified handoffs.

**Wire format** — what travels between systems.
- [olp-wire-canon](https://github.com/terryncew/olp-wire-canon): normative wire format and conformance suite for portable receipts.
- [openline-core](https://github.com/terryncew/openline-core): the 2025 protocol origin. Preserved as research reference.

**Evidence** — what proves what happened.
- [openline-otel](https://github.com/terryncew/openline-otel): portable signed receipts from OpenTelemetry traces.
- [openline-claim-graph](https://github.com/terryncew/openline-claim-graph): source-anchored claim graphs — what supports what, what changed, what breaks downstream.

**World** — the shared testbed.
- [openline-world](https://github.com/terryncew/openline-world): shared-agent world, local developer preview. Agents act only through receiver-owned authorization; owners hold their own authority.

**Conformance** — what "correct" means.
- [agent-authority-conformance-benchmark](https://github.com/terryncew/agent-authority-conformance-benchmark): authority-lifecycle conformance (delegation → revocation → restart → owner-key replacement → single-use replay). Experimental, for public review.

## Provenance

What I thought, and when: [Sir Terrynce's Almanac](https://terrynce.substack.com).
What I built, and when: this account. Frozen experiment records stay frozen; superseded work stays in the history.
