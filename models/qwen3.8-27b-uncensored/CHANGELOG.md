# Qwen3.8-27B-Uncensored (OrcaRouter) — Changelog

Dated history for the Qwen3.8-27B-Uncensored (orcarouter) configs in this repo.
Append-only — add a new entry, don't rewrite past ones.

## 2026-10-14 — initial import: the OrcaRouter abliterated INT8 build (W8A8)

Added the model `qwen3.8-27b-uncensored` with its one slug,
`vllm/qwen38-uncensored-dual-max` (port 8043, incubating — launch requires
`--force`; hidden from `switch.sh --list`, revealed by `--list --all`).

**The weights** are `orcarouter/Qwen3.8-27B-Uncensored-INT8` (31.2 GB;
`models-cache/qwen3.8-27b-uncensored-int8/`): a **gated HF repo** — accept the
author's terms on HF first, then the accepted token belongs in
`~/.config/club-3090/secrets.env` for `setup.sh` to pull the repo. The build is
a **single-direction abliteration** of Qwen3.8-27B (layer 38, 131 matrices,
applied consistently to the MTP head): per-channel INT8 weights + dynamic
per-token INT8 activations via compressed-tensors `int-quantized` (fully
data-free — 400 language-model linears; vision tower / norms / embeds /
`lm_head` / GDN `in_proj_a+b` stay BF16; the MTP head is re-injected in BF16 as
a separate `model-extra` shard). **License is Apache-2.0, inherited from the
base model** — abliteration and quantization do not change it.

**The compose** is a replica of `vllm/qwen38-27b-dual-max`: same TP=2 @ 262144 +
fp8/e4m3 KV + MTP n=3 + 2-seq stack; only the weights path, the served name, the
service/container name and the port differ. The load path is **config-driven** —
vLLM takes the W8A8 scheme from the checkpoint's own `quantization_config`, and
the compose deliberately passes NO `--quantization` flag (the author's card is
explicit about that). Unlike the FP8 sibling's weight-only Marlin W8A16, W8A8 is
a genuine INT8 tensor-core compute path on Ampere sm_86 — the first quant tier
on this model family that buys decode speed here, not just memory; the quality
of the data-free dynamic activation quant is unmeasured on this stack (the
first bench here is the test).

**Not booted at import time.** The author verified this exact INT8 build on
vLLM + MTP on an H200 (0/5 refusals on their harmful-prompt probe vs 64–99% for
the base; the sibling FP8 card reports capability within ~1.3 pt of the base).
Everything in the compose header is the sibling's text until this model's own
gates run. ⚠️ ABLITERATED — the refusal alignment is removed; research use
only, and the authors accept no liability for use.

Promotion ladder: boot + `verify-full.sh` → 🧪 Experimental; then
`verify-stress.sh` + `bench.sh` + `soak-test.sh` + `quality-test.sh` (8-pack) →
⚠️/✅, at which point this model's own measurements replace the sibling's in the
compose header.
