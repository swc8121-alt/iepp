# IEPP vNext Private Core Lab

Status: research reference implementation; not production ready.

This is a clean implementation of anchored execution-lineage continuity. It
does not reuse the earlier statistical trajectory experiments and does not
include the paused Fingerprint work.

Implemented primitives:

- Ed25519-authenticated transition evidence;
- verifier-issued, entity/domain-bound, expiring, single-use challenges;
- committed runtime entropy with declared source policy;
- atomic single-successor canonical registry;
- replay, rollback, losing-fork and substitution rejection;
- append-only hash-chained audit events and signed checkpoints;
- authorized key migration and split-view checkpoint detection.

This reference checks continuity under one registry policy. Policy selects an accepted successor; it cannot identify an original. Distinct records need not imply distinct agents, and identical records cannot distinguish their producers.

## Run the validation

```bash
cd reference/iepp_vnext
python -m unittest discover -s tests -v
python benchmark.py --valid-steps 50000 --attack-trials 10000 --fork-races 1000
python negative_boundaries.py --predictable-steps 1000
python entropy_ablation.py --replay-trials 10000 --fork-races 1000
python performance.py --iterations 10000
```

Machine-readable outputs are stored under `results/`. The entropy ablation is
an experimental comparison variant, not a deployable IEPP wire profile.
