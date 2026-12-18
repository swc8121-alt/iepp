# IEPP Roadmap

The roadmap prioritizes a narrow, testable continuity claim before broader identity, provenance, robotics, or standards positioning.

## M1 — Core specification

Status: In progress

- define terms, roles, state machine, and non-claims;
- specify canonical single-successor acceptance;
- define verification outcomes and evidence levels;
- separate protocol measurement from governance;
- report when execution records first differ, holding other inputs fixed, independently of the registry decision.

Exit criterion: reviewers can state exactly what IEPP verifies and what it does not.

## M2 — Threat model and test plan

Status: In progress

- formalize replay, rollback, fork-race, substitution, entropy degradation, migration, and registry-equivocation games;
- publish negative controls and success conditions;
- map every existing experiment to the claim it supports or does not support.

Exit criterion: an independent reviewer can implement the attack games without private assumptions.

## M3 — Reproducible reference implementation

Status: In progress

- prover, verifier, and canonical registry reference components;
- explicit message formats and versioning;
- deterministic test vectors plus runtime-entropy profiles;
- automated replay, rollback, and fork tests;
- machine-readable result manifests.

Current evidence: an L1 in-memory core, durable compare-and-swap component, machine-readable manifests, a signed
HTTP safe-resume loopback race, and bounded F00-F12 single-host observations exist. Full crash-consistent integration and independent reproduction remain open.

Exit criterion: clean installation and repeatable tests on at least two independent environments.

## M4 — Adversarial runtime validation

Status: In progress

- VM snapshot and simultaneous fork race;
- storage and process rollback;
- RNG freeze, substitution, and degradation;
- stale registry write and split-view simulation;
- authorized migration versus unauthorized clone.

Current evidence: the signed HTTP-registry loopback harness covers two same-credential successor races (fresh
post-restore challenges and a shared pre-restore challenge). A separate [two-VM run](experiments/a3-virtualbox-2026-10-27/README.md) recorded 22 trials at L1. Rollback-resistant challenge storage and hostile-runtime tests remain open.

Exit criterion: limitations and detection behavior are documented for every attack class.

## M5 — Hardware-backed profile

Status: Planned

- integrate one TPM or TEE first;
- bind keys and state to platform evidence;
- evaluate monotonic or rollback-resistant storage;
- measure latency, throughput, storage, recovery, and failure modes.

Exit criterion: one independently reproducible L2 protected-runtime prototype. L3 additionally requires witnessed
registry evidence such as quorum, transparency gossip, or external anchoring.

## M6 — Paper revision and external review

Status: Planned

- align the paper's central claim with the core specification;
- distinguish conjectures, empirical results, and formal properties;
- include failures and limitations;
- obtain independent security and systems review.

Exit criterion: submission-ready manuscript with a reproducibility package.

## M7 — Narrow MVP pilot

Status: Planned

Initial use case: AI-agent session continuity for a high-value workflow.

- SDK integration;
- verification API;
- canonical registry and audit view;
- fork, replay, rollback, migration, and recovery demonstrations.

Exit criterion: one bounded pilot with explicit threat and evidence levels.

## Standards direction

Standards work begins with vocabulary, message formats, result codes, evidence profiles, and test vectors. Broad infrastructure claims follow only after independent implementation and review.
