# IEPP Documentation

This directory is the current technical source of truth. Root-level whitepapers remain available as historical research records.

Readers encountering IEPP for the first time should begin with [`IEPP_Research_Evolution.md`](IEPP_Research_Evolution.md). It identifies which early hypotheses were supported, which failed, and how the current registry-relative canonical-continuation question emerged.

Read the Core for continuity decisions and the threat model for evidence that can distinguish execution histories. Do not infer agent identity or unauthorized copying from different commitments alone.

## Current normative-direction drafts

1. [`IEPP_Core_Specification_v0.2.md`](IEPP_Core_Specification_v0.2.md)  
   Executable protocol model, signed evidence, single-use challenges, canonical acceptance, audit, migration, and explicit limits.

2. [`IEPP_Threat_Model_v0.1.md`](IEPP_Threat_Model_v0.1.md)  
   Trust assumptions, adversary classes, attack games, out-of-scope conditions, and reporting rules.

3. [`IEPP_Core_Validation_v0.2.md`](IEPP_Core_Validation_v0.2.md)  
   Reproduction commands, large-run results, performance measurements, and required negative findings.

4. [`IEPP_Public_Evidence_Boundary_v0.2.1.md`](IEPP_Public_Evidence_Boundary_v0.2.1.md)
   Public claim boundary, supplemental durability observations, and deliberately non-public operational material.

## Experimental runbooks

- [`A3_VirtualBox_Runbook_KO.md`](A3_VirtualBox_Runbook_KO.md) — signed same-credential fork/rollback procedure over the HTTP registry and controlled VirtualBox workflow.
- [`A3_Race_Batch_KO.md`](A3_Race_Batch_KO.md) — two-worker repeated race harness, schedule-quality rules, and evidence-audit procedure.
- [`A3_Evidence_Report_2026-09-20_KO.md`](A3_Evidence_Report_2026-09-20_KO.md) — actual VirtualBox restore evidence plus independently audited 22- and 220-trial two-VM results.
- [`A3_VirtualBox_v0.2.3_Evidence_2026-10-22_KO.md`](A3_VirtualBox_v0.2.3_Evidence_2026-10-22_KO.md) — exact-package 22-trial actual-VM run, public evidence bundle, independent audit, clone-first negative result, and L1-only interpretation.

These are working drafts. They guide implementation and experiments but do not yet define a stable interoperable wire protocol.

## Critical review

- [아스트라 반례 검토, 2026-09-21~22](IEPP_Astra_Negative_Review_2026-09_KO.md): 대화 기반 보고와 해당 실행 원시 증거의 미연결 상태, 원본성 주장에 대한 반례, 별도 A3 보관 증거 및 L1 경계.

## Dated experiment evidence

- [A3 VirtualBox observations, 2026-09-14](../experiments/a3-virtualbox-2026-09-14/README.md): raw result logs, Korean report, hashes, limitations and the next-stage plan. This package is partial L1 evidence and does not revise the normative claim boundary.

## Historical sequence

This table is a navigation aid rather than a ladder of increasingly proven claims. In particular, the v0.4 statistical result was negative and caused a change in the governing mechanism.

| Stage | Central question | Current interpretation |
|---|---|---|
| v0.1 | Can intrinsic entropy serve as an identity signal? | Entropy contributes divergence but does not select a canonical identity |
| v0.2 | Do simulated responses remain unique and attack-resistant? | Useful empirical baseline; finite failure counts are not proofs |
| v0.3 | Can continuity be measured as a trajectory? | Challenge binding and commitment chaining are core; statistics are auxiliary |
| v0.4 | Can statistics distinguish an original from a clone? | Reported negative result: canonical registry is required |
| v0.5 | How could policy and deployment use continuity evidence? | Governance and application policy must remain distinct from protocol measurement |
| Core v0.1 | What exactly is verified? | Valid continuation of an anchored canonical execution lineage |
| Core v0.2.1 | Can verification, durable acceptance, and retry outcomes be stated consistently? | Acceptance requires a confirmed canonical commit; bounded durability observations and rollback limits remain explicit |

## Documentation rules

- Current technical claims must link to evidence or be labeled as conjecture/design work.
- “Intrinsic Entropy Proof of Presence,” “trajectory-based identity protocol,” and “AI existence proof” are historical project terminology, not names or guarantees of the current protocol.
- “Clone detection” must specify whether it means divergence observation, anomaly detection, or canonical fork rejection.
- Statistical results must not be described as canonical identity decisions.
- Hardware-backed claims require hardware-backed tests and an identified evidence level.
- Migration and recovery must be visible, auditable policy events.
- “Execution lineage” means a lineage of registry-approved records, not proof that one process executed continuously.
- Requiring recovery to be an auditable policy event does not establish that safe post-compromise recovery has been demonstrated.

## Planned documents

- message and wire-format specification;
- canonical registry consistency profile;
- entropy source and health-test profile;
- migration and recovery profile;
- reproducible test-vector package;
- TPM/TEE integration profile;
- privacy and selective-disclosure analysis.
