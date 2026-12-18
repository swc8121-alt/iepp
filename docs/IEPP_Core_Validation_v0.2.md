# IEPP Core Validation v0.2

Status: reproducible L1 software experiment; not a production security claim  
Date: 2026-08-28; A3 integration update: 2026-09-06

## Interpretation for current readers

This dated report measures acceptance, not agent identification. Record the shared predecessor, first observable difference (if any), and registry outcome separately. A losing candidate is not necessarily unauthorized. The [later two-VM A3 batch](../experiments/a3-virtualbox-2026-10-27/README.md) is separate evidence, not a rerun of the loopback test.

## Controlling result

The reference implementation supports a narrow, registry-relative claim:

> Given an enrolled authentication key, the current canonical head, a fresh single-use challenge, an allowed
> entropy-source profile, and an atomic registry update, the verifier rejects replay, rollback, field substitution,
> and losing non-canonical forks as the next canonical continuation.

The implementation uses Ed25519-signed transition evidence, length-prefixed domain-separated hashing, entity and
domain-bound challenges, monotonic counters, an atomic single-successor rule, hash-chained audit events, signed
checkpoints, and dual-signature key migration.

## Reproduction

From the repository root:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m unittest discover -s reference/iepp_vnext/tests -v
python reference/iepp_vnext/benchmark.py
python reference/iepp_vnext/negative_boundaries.py
python reference/iepp_vnext/fault_injection.py
python reference/iepp_vnext/bounded_model.py
python reference/iepp_vnext/performance.py
python reference/iepp_vnext/a3_safe_resume_demo.py --workspace ./a3-demo-output --trials 25
```

## Results

| Test | Result |
|---|---:|
| Core, durable-store, and A3 tests | 20 passed |
| Valid sequential transitions | 50,000 / 50,000 accepted |
| Exact replay false accepts | 0 / 10,000 |
| Rollback or losing-fork false accepts | 0 / 10,000 |
| Signed-field substitution false accepts | 0 / 10,000 |
| Concurrent fork races | 1,000 |
| Double acceptance in fork races | 0 / 1,000 |
| Shuffled network delivery | 2,000 eventually accepted with ordered buffering/retry |
| Duplicate redelivery | 2,000 / 2,000 rejected as replay |
| Bounded abstract states explored | 1,063,623 |
| Bounded abstract transitions explored | 2,319,131 |
| Bounded invariant violations | 0 |
| A3 signed HTTP loopback races | 100 mixed challenge trials |
| A3 double accepts / simulated double actions | 0 / 100; 0 / 100 |

With zero observed false accepts in 10,000 trials, the finite-sample 95% upper bound is approximately 0.02995% per
tested attack class. With zero double accepts in 1,000 races, the corresponding upper bound is approximately 0.2991%.
These are statistical observations, not cryptographic proofs.

## Performance

Measured on the recorded single-process Linux host with an in-memory registry:

| Operation | Mean | p95 |
|---|---:|---:|
| Challenge issue | 0.0030 ms | 0.0038 ms |
| Prover transition and Ed25519 signature | 0.0430 ms | 0.0568 ms |
| Registry verify and advance | 0.1189 ms | 0.1547 ms |
| Signed checkpoint | 0.0344 ms | 0.0349 ms |

The 50,000-step end-to-end loop processed about 6,050 transitions per second. Network, consensus, durable database,
and hardware-attestation latency are excluded.

## Durable canonical-head component and supplemental prototype

The SQLite WAL/FULL-synchronous compare-and-swap component passed:

- canonical-head persistence across close and reopen;
- exactly one commit from two concurrent successor attempts;
- rollback of both evidence and head changes after an injected pre-update failure.

It is a tested storage component, not yet a complete production registry integration.

A separate single-host SQLite research prototype also completed deterministic F00-F12 cases for pre-commit faults,
commit-response loss and exact retry, two-writer successor races, restart checkpoint validation, corruption handling,
and internally consistent old-snapshot restoration. The observed retry result confirms an earlier commit without a
second state advance; it does not turn replay into a new acceptance. Exact schema, write order, and recovery policy
remain outside the public L1 claim.

## A3 signed safe-resume loopback

The A3 harness places the same deliberately cloneable Ed25519 lab key, counter, and canonical head in two candidate
branches. Each branch signs a transition and submits it through a threaded HTTP adapter to one SQLite-backed registry.
The application-side gate records a simulated protected action only after registry acceptance.

In 100 loopback races, comprising 50 fresh post-restore challenge trials and 50 shared pre-restore challenge trials,
the registry accepted exactly one successor and the cooperative gate executed exactly one simulated action per trial.
No double acceptance was observed. This is a finite single-host network integration result, not an actual VirtualBox
run, proof against malicious gate bypass, durable-challenge test, partition test, or production security result. The
machine-readable summary is `reference/iepp_vnext/results/a3_safe_resume_loopback_v2.json`.

## Required negative results

### Predictable entropy is accepted

One thousand unique but fully predictable counter-derived entropy values were accepted when labeled as an allowed
source. A commitment can detect immediate repetition; it cannot prove unpredictability or source integrity.

### Full key and state compromise wins by race

A clone holding the current state and valid signing key was accepted when submitted first. The later legitimate
branch was rejected as a losing fork. IEPP does not infer a metaphysical original from two equally authorized copies.

### Isolated registries can split

Two isolated registry views each accepted a different successor. Comparing signed checkpoints detected the conflict.
Gossip, quorum, transparency logging, or external anchoring is required to expose equivocation.

### Lost registry state reauthorizes stale lineage

A registry reinitialized from genesis accepted a stale branch. Durable transactional state and anchored recovery
checkpoints are mandatory.

## Interpretation

Runtime entropy can contribute to observable divergence but does not choose the canonical branch. Canonicality comes from the
registry and policy. Claims must identify their evidence level:

- L1: software key/state, declared software entropy, single registry;
- L2: protected runtime and platform attestation;
- L3: witnessed or quorum registry;
- L4: evaluated physical binding.

This v0.2 implementation and its results are L1 unless a test explicitly states otherwise.

## Remaining work

- publish an independently reviewable integration profile for cryptographic verification and durable storage without
  exposing deployment credentials or operational recovery controls;
- test process-kill, filesystem and disk faults; independently reproduce the later two-VM observations;
- implement and test multi-registry checkpoint gossip/quorum;
- inject process crashes, disk faults, packet loss, partitions, and recovery events;
- define TPM/TEE/PUF evidence profiles;
- perform unbounded formal analysis with an appropriate specification tool;
- obtain independent cryptographic and distributed-systems review.
