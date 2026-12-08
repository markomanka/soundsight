# Experiments

Decisions that depend on measurement are made by experiment, recorded here as
`EXP-NNNN-short-name.md`. Decision records cite them on their "Experiments:" line, and
CI checks that every cited experiment exists (`tools/check_docs.py`).

## The pre-registration rule

Proposed by Kimi (kimi.ai) on 2026-11-15 and adopted for all experiments from EXP-0003.

1. Before any measurement, the experiment file states the question, the workload, the
   metrics and the thresholds that will decide the outcome, and is committed.
2. No option may be judged on a criterion added after results are seen. If a criterion
   turns out to be wrong, the change and the reason are recorded in the file, dated.
3. Results are added to the same file; the protocol section is not rewritten.
4. An experiment run before its protocol was committed is labelled **retrospective**.
   It may support a decision, but its thresholds do not have the standing of
   pre-registered ones.

Thresholds that CI enforces live in `docs/quality/budgets.toml`, each marked as
pre-registered or retrospective.

| ID | Question | Status |
| --- | --- | --- |
| EXP-0001 | Which language and libraries for the real-time kernel? | Protocol drafted; deferred, to be revised before it runs |
| EXP-0002 | Waves or rays for the acoustic engine? | Complete; retrospective |
| EXP-0003 | Does the engine reproduce the echoes of the size-discrimination discs? | Run 2026-11-16, corrected 2026-11-17: valid for 10 of 15 trials; re-run by CI |
| EXP-0007 | How fine must a waypoint's orientation grid be? | Draft for review, 2026-12-08; not yet pre-registered |
| EXP-0006 | Can a per-disc echo cache render trials with all-orders accuracy within budget? | Concluded 2026-11-28: R3 passes every gate and renders exercises |
| EXP-0005 | How to render exercise trials with the accuracy of increment 2, within budget? | Concluded 2026-11-27: no candidate passes every gate; R2 (all orders) renders exercises by rule 3; cost with broadband clicks is the next problem |
| EXP-0004 | Which higher-order edge diffraction closes the gap? | Concluded 2026-11-17: no candidate passes every gate; C2 (all orders) becomes engine increment 2 by rule 3; full-band rendering cost is the next problem |
