# IEPP — Individual Entity Proof Protocol

**Execution continuity and evidence for distinguishing AI agent runs**

IEPP is an early-stage research protocol exploring how a verifier can determine whether an enrolled digital entity remains on an accepted execution lineage over time.

> Credential authenticity is not execution continuity.

**Conceived and developed by [Woocheol Seo](https://entropyproof.com/), independent researcher.**

Canonical one-sentence description:

> IEPP is a registry-relative protocol for testing whether an AI agent or other digital entity presents the next policy-authorized continuation of a previously accepted execution lineage.

Canonical attribution:

> Individual Entity Proof Protocol (IEPP), conceived and developed by Woocheol Seo. The current public claim is limited to policy-relative canonical continuation under declared trust assumptions; it is not a proof of physical uniqueness, metaphysical originality, or entropy quality.

Earlier project materials used the names **Intrinsic Entropy Proof of Presence**, **Trajectory-based identity protocol**, and the broader phrase **AI existence proof**. These are retained only as historical research terminology. The historical v0.3-v0.5 whitepapers are preserved as dated research records, while **Individual Entity Proof Protocol (IEPP)** is the sole current protocol name and **policy-relative canonical continuation** is the current claim. The [research evolution map](docs/IEPP_Research_Evolution.md) identifies which historical hypotheses were retained, rejected, or narrowed.

## New to IEPP?

IEPP developed through several hypotheses rather than from a single confirmed premise. Early work tested entropy-driven divergence and statistical continuity. The statistical original/fork hypothesis did not hold, and the project consequently moved to explicit, registry-relative canonical continuation. Read [`docs/IEPP_Research_Evolution.md`](docs/IEPP_Research_Evolution.md) for the evidence-led progression from the initial concept to the current protocol, including negative results and superseded interpretations.

For the shortest professional path through the current work:

1. read the [research evolution](docs/IEPP_Research_Evolution.md);
2. read the [arXiv manuscript source](paper/iepp_arxiv_v1.tex);
3. inspect the [core specification](docs/IEPP_Core_Specification_v0.2.md) and [threat model](docs/IEPP_Threat_Model_v0.1.md);
4. reproduce the [reference implementation](reference/iepp_vnext/) and compare its machine-readable results.

## Status

- Research specification: v0.2.1 working draft
- Experimental evidence: L1 software experiments, archived A3 race batches, an exact-package v0.2.3 actual-VM run, and a later [two-VM VirtualBox snapshot/restore observation](experiments/a3-virtualbox-2026-10-27/README.md); no hardware attestation
- Production readiness: not production ready
- Formal security proof: not established
- Patent status: PCT application filed
- License: Apache-2.0

## The problem

AI agents, avatars, robots, and long-running software entities can be copied, snapshotted, rolled back, migrated, and forked. Static identifiers, keys, model weights, or architecture can authenticate a credential or structure, but they do not by themselves describe whether one execution remained the accepted continuation of an earlier execution.

IEPP asks two questions:

1. **Continuity:** Does this transition extend the accepted lineage under the stated policy and registry view?
2. **Distinguishability:** After two runs start from the same state, when do their authenticated histories first differ, and which inputs explain the difference?

Only the first is the current L1 acceptance claim. The second is a research question. Different challenges alone can produce different records for one agent. Identical evidence cannot distinguish two runs. A policy-authorized migration may change the runtime while preserving continuity. Neither question asks which copy came first historically.

## What IEPP does

IEPP combines:

1. a fresh verifier challenge;
2. a commitment to evolving protected state;
3. runtime entropy with a declared trust level;
4. authenticated transition evidence;
5. a canonical lineage registry and acceptance policy.

The registry applies a single-successor rule: a candidate transition can advance the lineage only when its predecessor matches the current canonical commitment. Competing successors are treated as fork conflicts.

## What IEPP does not claim

IEPP does not by itself:

- prove consciousness, personhood, intention, or legal identity;
- determine a metaphysical “original” after cloning;
- select a canonical branch without registry or governance policy;
- replace signatures, FIDO-style authentication, TPM/TEE/PUF attestation, or provenance systems;
- guarantee security after complete compromise of every trust anchor;
- infer unauthorized copying from a difference between two records.

Different runtime entropy commitments can distinguish otherwise matched records. Repeated or copied inputs may leave them indistinguishable. **Entropy alone does not choose which branch is canonical.**
The L1 control path is challenge freshness, predecessor agreement, authenticated evidence, and atomic head replacement. Entropy commitments are declared policy and audit hooks.

## Architecture

```text
Governance / Policy
  enrollment, canonical policy, migration, recovery, disputes
                         |
Application / Registry
  canonical head, atomic successor acceptance, audit history
                         |
IEPP Protocol
  challenge binding, state commitment, transition evidence
                         |
Platform Trust
  software entropy -> OS/platform attestation -> TPM/TEE/PUF
```

## Repository guide

| Area | Start here | Purpose |
|---|---|---|
| Research evolution | [`docs/IEPP_Research_Evolution.md`](docs/IEPP_Research_Evolution.md) | Hypotheses, experiments, negative results, and the transition to the current formulation |
| Paper | [`paper/iepp_arxiv_v1.tex`](paper/iepp_arxiv_v1.tex) | Integrated protocol, TRP 2.0 model, evaluation, and limitations |
| Core protocol | [`docs/IEPP_Core_Specification_v0.2.md`](docs/IEPP_Core_Specification_v0.2.md) | Executable protocol model, acceptance order, evidence levels, explicit limits |
| Threat analysis | [`docs/IEPP_Threat_Model_v0.1.md`](docs/IEPP_Threat_Model_v0.1.md) | Trust assumptions, adversaries, attack games, limitations |
| Core validation | [`docs/IEPP_Core_Validation_v0.2.md`](docs/IEPP_Core_Validation_v0.2.md) | Positive tests, required negative results, performance, release limits |
| Reference core | [`reference/iepp_vnext/`](reference/iepp_vnext/) | Ed25519 evidence, one-time challenges, atomic registry, durable CAS tests |
| A3 safe-resume demo | [`docs/A3_VirtualBox_Runbook_KO.md`](docs/A3_VirtualBox_Runbook_KO.md) | Signed same-credential fork/rollback procedure over an HTTP registry |
| A3 evidence report | [`docs/A3_Evidence_Report_2026-09-20_KO.md`](docs/A3_Evidence_Report_2026-09-20_KO.md) | One captured VirtualBox restore path plus archived 22- and 220-trial two-VM race batches; no per-trial restore claim |
| A3 v0.2.3 actual-VM evidence | [`docs/A3_VirtualBox_v0.2.3_Evidence_2026-10-22_KO.md`](docs/A3_VirtualBox_v0.2.3_Evidence_2026-10-22_KO.md) | Exact release package, 22-trial VirtualBox evidence, independent audit, and explicit L1 claim boundary |
| Documentation index | [`docs/README.md`](docs/README.md) | Current and historical document map |
| Experiments | [`experiments/README.md`](experiments/README.md) | Reproduction instructions and interpretation rules |
| v0.3 code | [`experiments/iepp_v03_merged.py`](experiments/iepp_v03_merged.py) | Three-layer trajectory plausibility experiment |
| v0.4 code | [`experiments/iepp_v04_autocorrelation.py`](experiments/iepp_v04_autocorrelation.py) | Autocorrelation clone-separation experiment |
| Roadmap | [`ROADMAP.md`](ROADMAP.md) | Research and engineering milestones |
| Contributing | [`CONTRIBUTING.md`](CONTRIBUTING.md) | Reproduction, review, and contribution expectations |
| Security | [`SECURITY.md`](SECURITY.md) | Responsible reporting and current security boundary |

## Current experimental evidence

**27 October 2026 — [A3 two-VM evidence package](experiments/a3-virtualbox-2026-10-27/README.md):** a fixed 22-trial matrix ran against two distinct Ubuntu VMs and a separate HTTP registry process. All 22 trials met their scenario predicates. Eight controlled races had server-processing overlap, exactly one accepted successor, and no overlapping CAS critical interval. The package records 42 registry decisions and 46 successful snapshot restores. This remains an L1 registry-relative harness observation: guest candidates were not cryptographically authenticated, the registry was single and local, and no originality, clone-resistance, hardware, or distributed-safety claim is made. [한국어 증거 검토](experiments/a3-virtualbox-2026-10-27/EVIDENCE_REVIEW_KO.md) · [Runner](experiments/a3-virtualbox-2026-10-27/runner/README_KO.md).

**14 September 2026 — [A3 VirtualBox evidence package](experiments/a3-virtualbox-2026-09-14/README.md):** four paired trials each recorded one accepted successor, and a separate actual VM rollback submission was rejected (nine client records total). The shared-challenge serial case also matches the supplied server log. This is partial L1 coverage; controlled server-side overlap, the complete A3 matrix and hardware-backed L2 remain unvalidated. [한국어 보고서](experiments/a3-virtualbox-2026-09-14/REPORT_KO.md) · [Next-stage plan](experiments/a3-virtualbox-2026-09-14/NEXT_STAGE_KO.md).

| Observation | Reported result | Correct interpretation |
|---|---:|---|
| Fork divergence | 100% in 100 runs | Forks diverged immediately in the tested simulation |
| Simulated attacker success | 0 / 50,000 | No success under the implemented attacker models; not a proof |
| Statistical original/fork separation | Not achieved | The historical test did not reliably separate original and fork samples |
| Canonical lineage separation | 100% / 0% in reported runs | Registry-relative lineage checking distinguished accepted and non-accepted branches |
| Large uniqueness tests | 0 collisions in reported runs | Empirical collision observation, not a replacement for cryptographic bounds |
| v0.2 valid transitions | 50,000 / 50,000 accepted | In-memory Ed25519 reference core under the declared L1 model |
| v0.2 replay / rollback / substitution | 0 false accepts in 10,000 trials each | Finite empirical result; not a cryptographic proof |
| v0.2 concurrent fork races | 0 double accepts in 1,000 races | Atomic single-registry result; partitions require checkpoint gossip |
| v0.2.1 integrated durability prototype | F00-F12 deterministic cases completed | Supplemental single-host observation; not a general crash-consistency or production claim |
| A3 signed safe-resume loopback | 0 double accepts in 100 mixed challenge races | One online HTTP registry accepted exactly one signed successor and one cooperative simulated action per race; this was not a VirtualBox run |
| A3 captured VirtualBox restore path | P1→P2 accepted; restored stale P1 blocked | In the captured L1 run, a validly signed candidate from restored P1 was rejected as `ROLLBACK_OR_LOSING_FORK` after the registry had advanced to P2; operator-collected VM evidence, not hypervisor attestation |
| A3 two-VM race batch | 220 / 220 trials preserved one accepted successor; 0 double accepts | Fresh/shared two-worker races on one online registry; 66/220 had overlapping observed server-processing intervals; the batch did not restore a VM per trial and not every trial demonstrated overlapping server processing |
| A3 v0.2.3 actual-VM serial matrix | 22 / 22 scenarios passed; 36 snapshot restores and 37 VM starts/readiness successes | `VM_OBSERVED`, but the security claim remains `L1_REGISTRY_RELATIVE_CONTINUATION`; clone-first succeeded 4/4 when current head/state/credential were shared, so original-runtime identity and clone resistance were not established |
| Entropy-field ablation | 0 replay false accepts / 10,000; 0 double accepts / 1,000 races | Removing entropy fields did not change the tested serialization outcomes |
| A3 two-VM harness | 22 / 22 trials; 8 / 8 overlapping races with one accept | Snapshot/restore orchestration and single-registry semantics; unsigned guests and no hardware/originality claim |

The historical statistical test did not reliably distinguish original and fork samples. Current acceptance depends on registry policy. Record differences must be evaluated separately from acceptance.

### Supplemental entropy comparison (2026-09-11)

A [controlled L1 comparison](docs/IEPP_Entropy_Comparison_2026-09-11.md) separates same-input branch divergence from canonical successor serialization. It also corrects the entropy-ablation runner to use barrier-synchronized threads; the historical v1 runner checked competing branches sequentially. Changing predictable entropy passed the current immediate-repeat check, and a full key/state clone verified first was accepted in every ordered control. These observations do not establish entropy quality, original-only protection, or L2 evidence.

## Quick start

Requirements: Python 3.10 or later.

```bash
python -m venv .venv
```

Activate the environment:

```bash
# Linux/macOS
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Install dependencies and run the experiments:

```bash
pip install -r requirements.txt
python experiments/iepp_v03_merged.py
python experiments/iepp_v04_autocorrelation.py
python -m unittest discover -s reference/iepp_vnext/tests -v
python reference/iepp_vnext/a3_safe_resume_demo.py --workspace ./a3-demo-output --trials 25
python reference/iepp_vnext/benchmark.py
python reference/iepp_vnext/entropy_ablation.py --replay-trials 10000 --fork-races 1000
```

The experiments use runtime entropy, so exact numeric values can vary. Claims should be based on aggregate results, declared configurations, and reproducible manifests.

## Evidence levels

| Level | Trust basis | Intended use |
|---|---|---|
| L1 Experimental | Software state, OS entropy, authenticated transcript | Research and low-risk tests |
| L2 Protected runtime | Isolated key/state plus TPM/TEE/secure-element platform attestation | Hosted and device-bound agents |
| L3 Witnessed registry | Quorum, transparency gossip, or external anchoring | Split-view/equivocation detection |
| L4 Physical binding | Evaluated hardware identity plus PUF or protected physical entropy | Robots and safety-critical systems |

Existing public experiments are L1 unless explicitly stated otherwise.

## Whitepaper history

The original root files are retained to preserve the evolution of the idea. They are historical research records, not the current specification. Their hypotheses and terminology must be interpreted through the [research evolution and current evidence map](docs/IEPP_Research_Evolution.md):

| Version | Focus | Repository document |
|---|---|---|
| v0.3 | Trajectory continuity and three-layer verification | [`IEPP Whitepaper v0.3`](IEPP%20Whitepaper%20v0.3) |
| v0.4 | Canonical lineage and limits of statistical identity | [`IEPP Whitepaper v0.4`](IEPP%20Whitepaper%20v0.4) |
| v0.5 | Policy and deployment proposal | [`IEPP Whitepaper v0.5`](IEPP%20Whitepaper%20v0.5) |
| Changelog | Research evolution | [`IEPP Changelog`](IEPP%20Changelog) |
| Experiment notes | Original experiment guide | [`IEPP Experiments`](IEPP%20Experiments) |

Website series: [entropyproof.com](https://entropyproof.com/)

## Open research questions

- Can the TRP 2.0 game be connected to a formal reduction and composable guarantees under defensible assumptions?
- What minimum entropy profiles and health checks are required?
- How should a canonical registry prevent or reveal equivocation and partitions?
- How should authorized migration differ from unauthorized cloning?
- Which security guarantees become possible with TPM, TEE, monotonic counters, or PUFs?
- How can lineage evidence remain auditable without revealing sensitive internal state?
- Can independent teams reproduce the reported results and break the proposed assumptions?

## Project discipline

- Separate empirical evidence from formal proof.
- Publish failed hypotheses and negative controls.
- Identify the evidence level for every result.
- Keep canonical selection and governance outside the measurement claim.
- Treat TRP hardness as a conjecture until formally supported.
- Do not expose credentials, raw entropy, private state, or patent-confidential material.

## Public evidence boundary

The public repository exposes enough protocol semantics, L1 reference code, vectors, and negative controls to audit
the claims reported here. It does not publish deployment-specific entropy thresholds, recovery-authority workflows,
quorum tuning, hardware provisioning, customer policy, or operational detection rules. Those items are neither
necessary to reproduce the public L1 results nor validated as general protocol guarantees. See
[`docs/IEPP_Public_Evidence_Boundary_v0.2.1.md`](docs/IEPP_Public_Evidence_Boundary_v0.2.1.md).

## Citation

Until a stable archival citation is assigned, cite:

```text
Seo, Woocheol. Individual Entity Proof Protocol (IEPP):
Policy-Relative Canonical Continuation for Copyable AI Agents.
Research repository, 2026. https://github.com/swc8121-alt/iepp
```

BibTeX:

```bibtex
@software{seo_iepp_2026,
  author = {Woocheol Seo},
  title = {IEPP: Policy-Relative Canonical Continuation for Copyable AI Agents},
  year = {2026},
  url = {https://github.com/swc8121-alt/iepp}
}
```

## Collaboration

Constructive criticism, independent reproduction, protocol review, and adversarial analysis are welcome. Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) and [`SECURITY.md`](SECURITY.md) before opening a public report.
