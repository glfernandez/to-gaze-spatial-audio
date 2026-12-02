# B-GEN-01 — Stable Audio Small SFX runtime audit

Evidence date: 2026-12-02, Asia/Singapore. Owner B. Roadmap R4 / T16, T22, T27.

**Result: audit evidence ready; neural rendering remains blocked.** Cached source weights are authentic against official metadata. The official MLX inference files are absent, and the current pilot instruction prohibits new model downloads. No inference was attempted in this audit. There is no runtime exception to report: this is a static preflight failure on missing files, detected before invoking the auto-downloading CLI.

## Verified inputs

- Official code: `Stability-AI/stable-audio-3`, clean local checkout at `4007b6f2987bcb760626c2b4ae3e3541753984e9`.
- Source weights: `stabilityai/stable-audio-3-small-sfx`, revision `05ca3857881c94a2b84026b1111c537d78f5f9f0`.
- Optimized metadata: `stabilityai/stable-audio-3-optimized`, resolved revision `30cb2644da54bfa63275d1bc7f1fa67fc718680f`.
- Anonymous official metadata reads only. No weights fetched, installer run, login performed, gated terms accepted, or credentials read by the audit.

The following complete local files were hashed and matched the official repository's LFS SHA-256 and size at the pinned source revision:

| Source file | Bytes | Verified SHA-256 |
| --- | ---: | --- |
| `model.safetensors` | 2,270,384,940 | `ed9cf1b6172f1a8c2921a9560c21109ff3239524563ced9dce6dcdef41e2f515` |
| `t5gemma-b-b-ul2/model.safetensors` | 1,183,022,944 | `9b05ea5a4f211d023832f706fb2c0e83e4fc721b6da35ab69ceb0b55eb7800d3` |
| `t5gemma-b-b-ul2/tokenizer.model` | 4,241,003 | `61a7b147390c64585d6c3543dd6fc636906c9af3865a5548f27f31aee1d4c8e2` |

Header-only inspection found 685 F32 tensors in the SFX checkpoint: 438 model, 244 pretransform, 3 conditioner. The T5 file contains 340 BF16 tensors. These are source checkpoint formats; file authenticity does not establish compatibility with the MLX loaders or artistic quality.

## Exact runtime requirement

At this code revision, `optimized/mlx/scripts/sa3_mlx.py:294` preflights T5Gemma, DiT and decoder for plain text-to-audio. It adds the SAME-S encoder only when `--init-audio` is supplied. The tokenizer and model configuration are embedded in the optimized T5 NPZ (`models/defs/t5gemma_mlx.py:196`), so a separate downloaded tokenizer is not a substitute for that file.

All paths below are absent at the runtime's `optimized/mlx/models/mlx/` directory, including symlink checks. Sizes and hashes describe the remote files, not verified local copies.

| Optimized file | Needed for generic text pilot | Bytes | Official SHA-256 |
| --- | --- | ---: | --- |
| `dit_sm-sfx_f16.npz` | Yes | 919,193,814 | `7e702d2640699a57fe436ca975fda16832040ba568c1e092c2ae826987558118` |
| `same_s_decoder_f32.npz` | Yes | 218,090,820 | `909928a8e6937c1ebe6ac4b729f0462bd3773704a11ea18278e42671dc69bfe4` |
| `t5gemma_f16.npz` | Yes | 567,443,068 | `8deb20489f36d9aec539f26c9c67321f99bc5fe300d470435ed6e76be4f16bbd` |
| `same_s_encoder_f32.npz` | Only audio-input jobs | 214,946,620 | `a48f80d81c30d74c45e2a3047082c4891f715e24c44645adb9c1f4f07afdaf0c` |

This corrects a broader bundle-level assumption: the generic text pilot requires three NPZ files, not all four files offered by the installer.

## Dependencies, conversion and runtime behavior

The isolated environment is macOS arm64, with MLX/MLX Metal 0.32.5, NumPy 2.3.5, SentencePiece 0.2.3, Hugging Face Hub 2.5.0, SoundFile 0.14.0 and Safetensors 0.8.0. Installed version metadata satisfies the listed minimums for the text CLI. Pillow is absent but is documented for optional training demo images. Torch and Transformers are absent; neither is required for the inspected pure-MLX NPZ route. No import/Metal smoke test or end-to-end compatibility test was performed, so metadata compatibility is not execution proof.

`scripts/export_base_npz.py` documents and implements DiT/conditioner conversion for training base checkpoints. Its converter skips the pretransform and T5 backbone. It does not provide a complete, validated conversion of these cached files into the three inference NPZ components. Local conversion remains an unverified alternative, not a promised fix. No conversion was run and no new converter was implemented.

`scripts/weights.py:145` resolves missing files with `hf_hub_download` without a pinned revision or `local_files_only`. It also treats any symlink as present, including a dangling one. Running the unguarded CLI would therefore violate the current no-download instruction. A future offline launcher must first require real files, verify their hashes/revisions, isolate cache/output locations and disable Hub networking; any missing file must stop before model import. The default T5 path is also checked by preflight even if a custom T5 argument is supplied.

The normal CLI imports `load_conditioner_from_npz`. The separate legacy helper `models/defs/sa3_pipeline.py:185` has a Torch pickle fallback with `weights_only=False` for non-safetensors checkpoints. That helper must not be selected for this pilot. No `trust_remote_code` path or pickle checkpoint was used. This is a focused runtime-path review, not a security certification of every repository file.

`--free-models` defaults to on (`sa3_mlx.py:453`) and releases models between stages. The CLI documents 44.1 kHz stereo PCM16 WAV output. Both memory behavior and actual WAV properties still require measurement during a successful run.

The local model card references the Stability Audio Community License and Gemma terms; code has a separate MIT license. Official metadata marks the source repo gated and optimized repo ungated. Neither the ungated flag nor the code license establishes production rights. No access gate or licence acceptance was bypassed. Production rights remain a separate recorded dependency.

## Resource accounting

The entire isolated workspace was counted, including retained Magenta weights, SFX source weights, environment, official code and local evidence. No model cache was removed.

- Allocated: **6.1646 GiB** (6,464,056 KiB at the measurement).
- Current cap: **8 GiB**. Disk free: **107.42 GiB**, above the 30 GiB floor.
- Three required NPZ files: **1,704,727,702 bytes / 1.58765 GiB**.
- Hypothetical retained total: **7.7523 GiB** before allocation rounding, temporary download files, logs and outputs. Remaining nominal margin: **266,013,546 bytes**, roughly 254 MiB. Avoid duplicate downloads/copies and remeasure continuously if later authorized.
- Physical memory: **32 GiB**; the latest `memory_pressure -Q` sample reported **43% system-wide free**. This fluctuates and is not an inference peak measurement.
- Additional runtime target: **at most 12 GiB**, one heavy model at a time. Feasibility remains unverified; on-disk weights do not bound tensors, activations, Metal cache, or host allocations.

## Smallest fix and stop boundary

The smallest identified official-runtime fix is to supply exactly the three pinned optimized files above, then hash-verify and guard the existing CLI for offline use. Nominal storage fits the cap with limited margin; memory has not been proven. **Acquiring these files requires changing the current no-new-model-download instruction. Nothing was acquired.** A separately scoped conversion investigation is possible but has no validated complete route yet and may also need temporary disk/memory accounting.

After the resource dependency is resolved, the existing authorized pilot is two clearly labelled non-production, generic clips: an 8–10 second enclosed-room ambience with no voices/music, and a dry short ordinary door/object effect. Record actual prompt, seed, steps, model/code revisions, wall time, host/MLX memory, duration, channels, sample format, peak and SHA-256. Keep technical, listened and artistic decisions separate. No private scene prompt or production cue is authorized by this audit.

**Receipt:** B-GEN-01 / evidence ready / outcome blocked by missing runtime-format weights and current acquisition limit. No neural audio generated, no listening performed, no phase acceptance or product readiness claimed. B-GEN-02 still depends on A's schema; B-GEN-03 still depends on an approved compatible runtime. The detailed local verification JSON preserves fetched metadata, inspected code hashes, file checks and resource measurements.

## Public source locators

- [Pinned official inference code](https://github.com/Stability-AI/stable-audio-3/blob/4007b6f2987bcb760626c2b4ae3e3541753984e9/optimized/mlx/scripts/sa3_mlx.py)
- [Pinned weight resolver](https://github.com/Stability-AI/stable-audio-3/blob/4007b6f2987bcb760626c2b4ae3e3541753984e9/optimized/mlx/scripts/weights.py)
- [Pinned source model metadata](https://huggingface.co/api/models/stabilityai/stable-audio-3-small-sfx/revision/05ca3857881c94a2b84026b1111c537d78f5f9f0?blobs=true)
- [Pinned optimized repository](https://huggingface.co/stabilityai/stable-audio-3-optimized/tree/30cb2644da54bfa63275d1bc7f1fa67fc718680f/MLX)
