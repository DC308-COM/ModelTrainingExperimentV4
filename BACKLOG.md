# BACKLOG

Second view of the [GitHub Issues tab](https://github.com/DC308-COM/ModelTrainingExperimentV4/issues) — every backlog item has a matching issue and vice versa, linked both ways.

## Open

### V4: Qwen4-35B-A3B-Unbound@v1.4 on Colab G4 Blackwell (Roundtable Evaluation 2026-12-22)

#### P0 — Launch Blockers & Correctness Bugs
- [ ] Cooldown checkpoint rotation deletes cooldown checkpoints and breaks DeltaW soup ([#2](https://github.com/DC308-COM/ModelTrainingExperimentV4/issues/2))
- [ ] Single-card `full_ft` bypasses `adamw_bnb_8bit`, OOMs 96 GB, and fails save/resume ([#3](https://github.com/DC308-COM/ModelTrainingExperimentV4/issues/3))
- [ ] Add missing `tiktoken` dependency to `code/requirements-qwen4.txt` ([#4](https://github.com/DC308-COM/ModelTrainingExperimentV4/issues/4))
- [ ] Fail fast on notebook `selection_hash` mismatch & reconcile `audit_v2` vs `v3_subset` format ([#5](https://github.com/DC308-COM/ModelTrainingExperimentV4/issues/5))
- [ ] Fix surviving multi-rank FSDP2 defects (N1 judge deadlock, NEW-D AC/FSDP class check, N6 DTensor masters load, PLE parity) ([#6](https://github.com/DC308-COM/ModelTrainingExperimentV4/issues/6))

#### P1 — High-Leverage Improvements Before Run A
- [ ] Select best checkpoint and early-stop on domain val loss instead of Wikipedia `general_512` ([#7](https://github.com/DC308-COM/ModelTrainingExperimentV4/issues/7))
- [ ] Add `eval_on_start=True` for step-0 baseline in general-regression guard ([#8](https://github.com/DC308-COM/ModelTrainingExperimentV4/issues/8))
- [ ] Fix `FrozenSuiteEvalCallback` Colab judge waste, post-cooldown blindspot, and full 2,000-row val overhead ([#9](https://github.com/DC308-COM/ModelTrainingExperimentV4/issues/9))
- [ ] Fix Colab G4 Blackwell (`sm_120`) packing detection and padded `tokens_per_step` accounting ([#10](https://github.com/DC308-COM/ModelTrainingExperimentV4/issues/10))
- [ ] Align `torch` and `triton` pins across `requirements-qwen4.txt`, SageMaker entry, and Colab ([#11](https://github.com/DC308-COM/ModelTrainingExperimentV4/issues/11))
- [ ] Validate checkpoint completeness on `--resume`, restore `CadenceCallback` refs on phase-1 resume, and scope `RouterLoadHook` to eval ([#12](https://github.com/DC308-COM/ModelTrainingExperimentV4/issues/12))
- [ ] Unify `eval_runtime.py` and `scoring.py` (stop strings, `vuln_class`/CWE/MATH parsers, `<think>` strip, `use_cache=True`) ([#13](https://github.com/DC308-COM/ModelTrainingExperimentV4/issues/13))
- [ ] Fix `train_meta.json` `base_model`/revision, device-relative `fused_head_gate` VRAM cap, AC gate check, and G4 96 GB Run A tuning ([#14](https://github.com/DC308-COM/ModelTrainingExperimentV4/issues/14))

#### P2 — Cleanup & Tech Debt
- [ ] Wrap `batch_generate` tokenizer/model state restoration in `try/finally` ([#15](https://github.com/DC308-COM/ModelTrainingExperimentV4/issues/15))
- [ ] Pin cloned repo commit and check `eval/manifest.json` in Colab preflight ([#16](https://github.com/DC308-COM/ModelTrainingExperimentV4/issues/16))
- [ ] Deduplicate decontam/paraphrase code, fix `run_eval.py` manifest path lookup, and fix SageMaker volume sizing default ([#17](https://github.com/DC308-COM/ModelTrainingExperimentV4/issues/17))

### Historical Epic (V2): Flash-Next abliterated QLoRA on Prod (CJ go 2026-11-21) ([V2 #1](https://github.com/DC308-COM/ModelTrainingExperimentV2/issues/1))

CJ explicit go 2026-11-21: train `huihui-ai/Huihui-Qwen3.8-Flash-Next-abliterated`
(512-expert MoE) with the comprehensive corpus and the v2 val-aware recipe +
three deltas (uncapped 1 epoch / eval every step / patience 3 + kill-safe best
LoRA). Prod `051146571531`, Free plan as-is ($200 credits), `ml.g6e.12xlarge`.
Infra side tracked in [ronin48llc/Aaron-AWS-Lab](https://github.com/ronin48llc/Aaron-AWS-Lab) issues #6-#10.

- [ ] Flash-Next trainer + entry point (MaterializedExperts, CJ deltas) ([#2](https://github.com/DC308-COM/ModelTrainingExperimentV2/issues/2)) — code written (`code/qlora_train_flashnext.py`, `code/sagemaker_entry_flashnext.py`), gate-validated on-instance pending
- [ ] Prod infra + ingress credential + corpus staging ([#3](https://github.com/DC308-COM/ModelTrainingExperimentV2/issues/3)) — templates in `Aaron-AWS-Lab/infrastructure/qwen-flashnext-prod/`, deploy pending
- [ ] Base staging job: HF download + fused-expert conversion + S3 ([#4](https://github.com/DC308-COM/ModelTrainingExperimentV2/issues/4)) — blocked on m5.4xlarge processing quota
- [ ] Feasibility gate + measurements + launch report ([#5](https://github.com/DC308-COM/ModelTrainingExperimentV2/issues/5)) — blocked on g6e.12xlarge training quota + staged data
- [ ] Full run + telemetry + burn warnings + best-adapter export ([#6](https://github.com/DC308-COM/ModelTrainingExperimentV2/issues/6)) — blocked on gate

## Done

- [x] v1 → V2 AWS content migration (2026-11-21, committed directly; no issue — predates epic)
- [x] 27B experiment: Run 2, Run 3, four-way benchmark, exec summary, Lab teardown (see `AWS_RUN_LOG.md`; ran under v1/Aaron-AWS-Lab tracking)

*Proudly Made in Nebraska. Go Big Red! 🌽 <https://xkcd.com/2347/>*
