---
library_name: peft
license: apache-2.0
base_model: nokeepai/Qwen4-35B-A3B-Unbound
tags:
- lora
- qwen4
- qwen4_moe
- continued-pretraining
- text-generation
---

# Lamarck-Qwen4-35B-A3B-Unbound-v4 (Draft Model Card)

A LoRA adapter for
[nokeepai/Qwen4-35B-A3B-Unbound](https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound)
(pinned to **`revision="v1.4"`**), produced via continued pretraining in
`DC308-COM/ModelTrainingExperimentV4` on Google Colab G4 (`RTX PRO 6000 Blackwell`, 96 GB).

> **Attribution:** Built on `Qwen4-35B-A3B-Unbound v2.0 by nokeep (https://nokeep.ai)` (weights pinned to `nokeepai/Qwen4-35B-A3B-Unbound` `revision="v1.4"`), derived from `Qwen/Qwen4-35B-A3B` (Apache-2.0; retain upstream `NOTICE` per Apache-2.0 §4(d)).

## Training Configuration (Run A)

- **Base weights:** `nokeepai/Qwen4-35B-A3B-Unbound` (`revision="v1.4"`, BF16, PLE offloaded to CPU)
- **Adapter:** LoRA `r=64`, `alpha=128` (~82M trainable params on `self_attn`, `linear_attn`, `mlp.shared_expert`; routed experts frozen)
- **Dataset:** `audit_v2` selection (`selection_hash` `588604dccb3e8eaaad3bc3741eb9523ba9a3612e164c903321396fdc93442e1e`)
- **Status:** Pre-training template; metrics and final checkpoint details to be populated after Run A completes.
