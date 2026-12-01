# Shared handoff and resource guide v1

Current prototype evidence: A owns contract1.2 and its strict handoff gate; 69 contract tests pass. B's versioned synthetic handoff passes 15 tests. Real scene readiness is recorded in B-LINK-01; no accepted real brief chain is claimed.

## Creative brief → provider job → take receipt

Extend the existing cuebook's `cue_batches`, `cues`, `assets`, `motifs`, `silence`, `dialogue_priority` and `alternate_intentions` rather than creating a competing creative model.

| Record group | Required content |
| --- | --- |
| Identity | schema/brief version; production and script revision/hash; scene/beat/cue/asset IDs; parent framework version/hash and review state |
| Evidence and intent | script anchors; KB principle IDs/locators; explicit source vs inference vs designer choice; dramatic function; intended audience effect; alternatives including silence |
| Audible sound | source/object/material; action; perspective/distance; acoustic space; texture/spectrum; envelope; density; repetition; exclusions |
| Cue lifecycle | preconditions; trigger/start; hold/duration; loop/one-shot; stop/release/fade; dependencies; dialogue priority |
| Asset construction | effect/ambience/music/silence; generated/procedural/recorded/layered route; stems; motif relationship; spatial intent/fallback; format; rights status |
| Provider job | input brief hash/version; model/runtime revision; exact prompt; conditioning and supported controls; seed/sampler settings; desired duration; unsupported fields and planned edits |
| Take receipt | take IDs; parent job/brief IDs; file metadata/hashes; render time and measured memory; technical checks; listening state; review decision and reasons |

Keep emotionally intended effect in the brief and physically audible characteristics in the prompt. An emotion alone is not a sound description. Exact cue timing, seamless loops, gain, fade curves and venue routing may require editing or playback instructions. Text prompting alone does not guarantee them. Music adds instrumentation, rhythm, harmonic character, density, motif evolution and vocals policy.

### Readiness and rejection

A valid reviewed parent framework and concrete scene brief are prerequisites for production-specific rendering. Reject failures with specific categories: `upstream_refusal`, `invalid_parent`, `missing_evidence`, `unsupported_action`, `abstract_sound`, `missing_lifecycle`, `missing_alternative`, `rights_unknown`, `provider_unsupported`, `technical_failure`, `artistic_mismatch`.

Report unknowns; do not fill them with invented evidence. A's validator must demonstrate refusal propagation and positive/negative cases. B's capability mapping must distinguish unsupported from unknown or untested behavior. A changed brief or framework makes dependent output stale pending review.

### Review loop

Designer chooses between alternatives and records the reason. A revises interpretation or intention; B revises acoustic implementation, route or edit according to that decision. A technical pass is not a listening result. Listening completion is not final cue approval. Rehearsal and venue acceptance are later evidence.

## Resource roles and current evidence

| Resource | Role | Evidence status |
| --- | --- | --- |
| Corrected KB01–05 candidate research | Principles and questions for design | Candidate evidence; applicability and incomplete locators require explicit limits |
| Existing synthetic cuebook | Structural example for shared records | Not a real-production scene plan; unvalidated measurement claims must not be inherited |
| Procedural generator scripts/WAVs | Deterministic baseline and controllable simple effects | Audio exists; artistic suitability remains review-dependent |
| Stable Audio 3 Small SFX | Prioritized generated effects/ambience candidate | Three explicitly authorized pinned MLX files verified; two generic offline WAVs technically measured; artistic assessment pending |
| Magenta RealTime 2 Small | Music/textural candidate | Prior runtime failure; retained and parked |
| ACE-Step 1.5 | Possible music alternative | Researched; no local successful pilot claimed |
| AudioGen / MusicGen | Alternative effects/music | Noncommercial weight restrictions; HOLD for the intended production route |
| Local script-analysis model | Private local reasoning aid | Prior global failure; capability and artistic sufficiency remain unproven |

## Official public entry points

- Stable model: https://huggingface.co/stabilityai/stable-audio-3-small-sfx
- Official runtime: https://github.com/Stability-AI/stable-audio-3/tree/main/optimized/mlx
- Official optimized weights: https://huggingface.co/stabilityai/stable-audio-3-optimized
- Magenta runtime: https://github.com/magenta/magenta-realtime
- ACE-Step: https://github.com/ace-step/ACE-Step-1.5

These are discovery references, not verified compatible revisions, completed downloads, or license approvals. Record exact inspected revisions and operation-specific rights before use. Code, weight, input/reference and output rights are separate records.

## Limits and private resources

The existing pilot envelope remains 8 GiB total new disk including retained resources/dependencies, at least 30 GiB free disk, a target of no more than 12 GiB additional runtime memory, and one heavy model at a time. The explicit three-file MLX download exception is complete. Further model downloads and music retries remain outside the current scope. This documentation does not change those limits.

Actual machine paths, source hashes, private project folders, thread links, failed-report metadata and a practical developer entry checklist are recorded only in the private Drive resource index. Private scripts and derived reports/briefs/prompts remain local under the established route. No credentials or production audio belong in the public repository.
