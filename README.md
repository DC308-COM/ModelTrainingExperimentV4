# ModelTrainingExperimentV4 — Qwen4-35B-A3B-Unbound v1.4 on Colab G4 Blackwell

Lineage: v1 = RunPod 27B r=16 experiment; v2 = AWS SageMaker 27B r=32; v3 = Qwen4-35B-A3B
prep + Lamarck v3 27B smoke on pluto 3×V100; **v4 = this repo**: Qwen4-35B-A3B Run A LoRA
targeting **`nokeepai/Qwen4-35B-A3B-Unbound` (`revision="v1.4"`)** on Google Colab G4
(`NVIDIA RTX PRO 6000 Blackwell Server Edition`, 96 GB).

Posture (operator decisions 2026-12-13/14, base updated 2026-12-21): **uncensored**
(`nokeepai/Qwen4-35B-A3B-Unbound@v1.4`, no re-censoring/refusal framing data);
**private-first** model/adapter weights, public training code/eval suite.

## Attribution & Model Card Notice
- **Base attribution (for title cards, model cards, and hosted/API listings per Apache-2.0 §4(d) & `NOTICE`):**
  `Qwen4-35B-A3B-Unbound v2.0 by nokeep (https://nokeep.ai)` (training weights pinned to `nokeepai/Qwen4-35B-A3B-Unbound` `revision="v1.4"`, derived from `Qwen/Qwen4-35B-A3B`).
- Draft model card template: `MODEL_CARD_V4.md`.

## Contents
- `colab/qwen4_g4_blackwell_launch.ipynb` — Colab G4 Blackwell launcher pinned to
  `nokeepai/Qwen4-35B-A3B-Unbound@v1.4` and the audited `audit_v2` subset.
- `docs/COLAB-G4-BLACKWELL-PLAN.md` — Colab G4 Blackwell specs, option decision, and staging plan.
- `docs/QWEN4-35B-TRAINING-PLAN.md` — Qwen4 training design decisions D1–D10 and gates.
- `docs/VERIFICATION-PLAN.md` — self-contained rev-2 brief for external frontier-model
  verification (interrogation list in §11).
- `code/qlora_train_qwen4.py`, `code/sagemaker_entry_qwen4.py`,
  `code/requirements-qwen4.txt` — trainer (param-path auto: LoRA r64 single-card /
  full-FT freeze-mask multi-rank; ESFT grad-mask path spec'd), entry, pins.
- `code/qlora_train_v2.py` etc. — v2 recipe retained as the proven baseline.
- `scripts/` — corpus merge (`merge_qwen4.py`), v3 subset (`v3_subset.py`), pluto prep
  (`v3-prep.sh`), weights stream (`orca_stream_dl.sh`).
- `reviews/` — roundtable briefs + closure-round brief; findings ledger in REVIEWS.md.
- `results/`, `AWS_RUN_LOG.md`, `EXEC_SUMMARY.md`, `MODEL_CARD_V2.md` — v2 historical
  record carried forward for continuity.

## Data freeze
45 shelves → 10,626,494 rows / 30,587,645,800 bytes, sha256
`74a5c45c058d53544d2adfc8c6151bbf585eb16e6e6ab5b3c62251ddd9230341` (telesto
`/NAS/Dropbox/Training Corpora/Qwen4-35B-2026-12-13/combined_qwen4_corpus.jsonl`).
Holdout: satellite + 2600 shelves (0.2743%); time holdout post-2026-11-19 + 90-day
pre-cutoff window. Frozen eval suite (public OOD official splits + ~500 shelf probes +
~200 post-cutoff CVEs + 200 pre-cutoff items) is sha256-manifested BEFORE training.

## Process rule (operator, 2026-09-27, amended 2026-10-20)
Changes are reviewed by a Flatline Roundtable on the working tree BEFORE commit;
every finding verified closed (CORRECT fixed / WRONG refuted / JUDGMENT operator);
fixes re-reviewed; commit only after a round with no surviving defect; push on
operator go (private repos auto-push once committed). The 2026-12-14 closure round
is in flight; this repo was seeded by explicit operator order ("put all of work in
there") carrying the then-current working tree, including uncommitted corrections.

## Compute
RunPod 1×A100-80 (LoRA r64 Run A) / 4×L40S or 2×A100 FSDP2 (full-FT / ESFT Run B);
pluto 3×V100 fp16 for the free v3 smoke; AWS quota-gated (requests CASE_OPENED).
Nothing launches until gates pass AND the operator picks compute.
