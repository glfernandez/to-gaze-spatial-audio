# Audio generation work map and developer coordination

Version 1.6 · Updated 2026-12-02 · Evidence snapshot 2026-12-02 · Documentation and bounded research planning.

The programme destination is human-led, source-grounded theatrical sound design: script and direction → whole-play sonic framework → scene/beat design → concrete sound briefs → alternative audio takes → human audition and refinement → approved assets → rehearsal → dependable offline performance.

This packet supplements the existing Master Roadmap v0.1 and Wayfinder crosswalk. It does not replace them, accept a research phase, or authorize product implementation. The founder has approved coordinating two specialties through one shared plan. Neither developer's uncompleted deliverables are marked complete here.

## Start here

- [Bounded work packets](work-packets.md): the next audio tasks and the research developer's repair handoff.
- [Handoff and resources](handoff-and-resources.md): common brief fields, capability mapping, return receipts, public sources, and change rules.
- [Runtime audit](B-GEN-01-runtime-report-v1.md): historical pre-download B-GEN-01 evidence; the current task board records the subsequent authorized download and partial render proof.
- [Sound capabilities](sound-capability-catalog-v1.json): ten proposed sound families, KB questions, routes and unproven coverage.
- [Candidate quality protocol](candidate-quality-protocol-v1.json): preserve intention, compare audible variants, record designer choices and rejection reasons.
- [Model expansion decisions](model-expansion-decisions-v1.json): when another model or fine-tuning is justified.
- [Integration check](B-LINK-01-integration-check-v1.md): contract 1.2, synthetic handoff and real-output readiness.
- [Task board](task-board.json): machine-readable snapshot with dependencies and acceptance requirements.

The private Drive resource index identifies the actual local evidence, source maps, and developer threads. Private scripts, reports, derived prompts, production audio, credentials, and machine paths are excluded from this public packet.

## Maps and ownership

| Map | Meaning |
| --- | --- |
| KB01–KB08 | Theatre/dramaturgy; artistic sound design; audio engineering; spatial acoustics; generation; live production; market intelligence; engineering architecture |
| R0–R6, then G0 | Governance/foundation; baseline; market; professional practice; generation; playback; integrated architecture; founder architecture decision |
| T1–T30 | Bounded research decision tickets in the existing Wayfinder map |
| D1–D8 | Later playback reliability, reusable contracts, generation backend, authoring, operator, production validation, independent pilots, release |

Individual KB research packets are candidate evidence, not completion certificates for an entire domain. A source inventory is not a working retrieval pipeline. A generated file is not artistic approval.

| Owner | Responsibility | Roadmap alignment |
| --- | --- | --- |
| A — research and architecture | Source-linked principles; whole-play/scene reasoning; creative briefs; upstream validator and repair | R3 / T9–T15, contributions to R6 |
| B — audio generation | Runtime feasibility; provider prompt/control mapping; reproducible takes; technical evidence | R4 / T16–T23, contributions to R6 / T26–T27 |
| A + B | Shared brief, job, receipt, rejection reasons and version lineage | T23 and T26–T27 |
| Founder / sound designer | Artistic direction and acceptance | Review checkpoints |

Keep the two specialties. Use one nominated integrator to reconcile their receipts; that operational nomination is still pending. Publishing this plan does not start a second agent, contact the other developer, or configure an automated watcher.

## Current evidence and the next checkpoint

Existing generic rain, tick and chime prototypes were procedural. After the founder authorized exactly three pinned official MLX files, all were downloaded and hash-verified. Stable Audio Small SFX has now completed both generic non-production engine tests: a requested 9-second enclosed-room ambience and a 3-second ordinary door effect, both 44.1 kHz stereo PCM16. Each used eight pingpong steps and CFG 1.0. Pre-PCM audio was finite with no out-of-range samples, and both local review copies match their originals by SHA-256. This proves execution and measured format/levels, not semantic or artistic accuracy. Listening is deferred to the later artistic review.

The door test originally stopped before model launch when a resource preflight failed, with follow-up macOS pressure readings at level 2. A later diagnosis found pressure normal at level 1. Only the pending door test was then run, successfully, with the same guards. No out-of-memory exception was observed and no claim is made about what caused the earlier system-wide warning. Guard diagnostics now name the failed condition and include review-folder copies in the combined disk count. No threshold was weakened and no user application was closed.

The runtime already uses Apple MLX/Metal, fp16 DiT/text, the required fp32 decoder, model release/cache clearing between stages, one short job per process, and CFG 1.0 to avoid a doubled conditional/unconditional batch. The largest conservative sum of host RSS high-water and MLX allocator stage peak was about 2.99 GiB; this may double-count shared memory and is not a complete physical-footprint trace. Both successful runs stayed at normal pressure in sampled supervision. Entire workspace plus new review copies used about 7.77 GiB against the 8 GiB cap; minimum free disk and the 12 GiB runtime target remained satisfied for these tests. No extra weights, encoder, adapters or dependencies were downloaded.

The research developer has delivered contract 1.2 and a starter question bank. B independently reran 69 contract tests, 14 question-bank tests and 15 versioned B handoff tests: all passed. The synthetic handoff calls A's strict handoff gate and traces a reviewed fixture through a concrete provider job and not-rendered take receipt. It enforces hashes, direction/idea linkage and supported requirements. This is an interface dry run; it does not execute a renderer or approve a real scene.

Local metadata-only checks of the actual analysis run found a structurally valid, self-hash-consistent framework awaiting review; eight direction records, none structurally valid; and no scene-brief records in the inspected run. The question-bank proof answered all twelve selected questions in each of two scenes. One record passed; the other failed on three page references outside its scene. Answers marked stated are model reports, not independent factual or artistic verification. The bank contains 33 questions: 29 usable candidates and four HOLDs. It remains a starter requiring designer review; beat-level anchoring remains a separate gap.

The three earlier interface defects have been addressed in contract 1.2. Real scene generation remains blocked by upstream content, acceptance and missing briefs. B sent the concrete test results and next dependencies to A. Original failed outputs remain invalid; the separate music pilot remains parked. No private artistic text, new audio, downloads or product implementation were used for this integration check.

The generic engine proof is technically complete; overall audio R&D remains open. We have not exhausted models, compared artistic quality, or established complete sound-class coverage. Next: review the question bank, repair failed anchors, add beat anchors, derive valid reviewed directions and concrete scene briefs, then map one selected brief and evaluate a small scoped take set and editing route. Procedural synthesis, recorded/Foley assets and hybrid layering remain alternatives; model comparisons should address measured gaps. Artistic audition is required later for sound selection. Private artistic text stays local. Both generic WAVs and the updated measured manifest were copied and hash-verified in the designated local review folder; no audio was uploaded by this documentation update. See the task board for the two technical results and exact next dependency.

## Capability coverage and designer choice

The target is a designer-led pool of useful sound candidates, grounded in reviewed dramatic intention and concrete acoustic briefs. A ten-family capability catalogue connects candidate KB questions to ambience, Foley, machines, impacts, organic sources, tonal textures, subjective transformations, music, spatial treatment and silence. This is a proposed engineering classification, not complete coverage or a validated textbook taxonomy. Relayed sources stay labelled and HOLD entries are excluded.

For each approved brief, the proposed next quality packet fixes a small candidate set, normally two candidates and one scoped revision, before rendering. Candidate records preserve the same intent, show which audible properties differ, and keep source identity, artefacts, exclusions, timing, dialogue and scene-fit checks explicit. The designer may select, combine, revise, reject all or choose silence. No model score or file-existence check establishes artistic quality. This proposal grants no additional rendering scope.

A model is added for a demonstrated unmet requirement with a suitable rights and resource plan. Fine-tuning remains a later option for a persistent, defined gap with suitable training/evaluation material. Exact controls, layering, Foley and spatial mixing can require other production routes. The catalogue promises explicit gap handling rather than universal sound generation.

## Bounded coordination rules

1. One active packet per developer. Each packet names one deliverable bundle, dependencies, acceptance evidence and a stop boundary.
2. Return a receipt before advancing: task ID, roadmap requirement, input versions, artifact hashes, actual checks, limitations, result and exact next dependency.
3. Separate proposed, measured, technically valid, listened, artist-approved and cue-approved states.
4. A refusal, empty analysis, invalid parent framework or missing concrete sound description blocks downstream scene rendering. Keyword counts alone are insufficient.
5. A repairs dramatic reasoning; B reports rendering limits. B must not invent events, intentions or acoustic details to fill upstream gaps.
6. Review after each packet. Routine work inside existing authorization does not require repeated permission; new resources or scope outside that envelope require a concrete decision.
7. Preserve source and brief versions. A changed framework makes dependent briefs and takes stale until reviewed. Updates are explicit; this snapshot is not a live synchronized controller.
8. Model quality remains an empirical question. Render metadata and waveform metrics do not establish artistic suitability; same-seed output need not be bit-identical across devices.
9. Generation and live playback remain process-independent. The offline runtime consumes approved assets only.

The master work sequence, owner boundaries and acceptance criteria are ready. The contract and provider mapping now have prototype test evidence. Real source-grounded scene records, beat records, acceptance and the bounded scene take loop still need completion. No working end-to-end pipeline is claimed. Product implementation remains behind G0.

This update records the explicitly authorized three-file download and two successful offline generic tests; the earlier pressure stop remains in history. No product implementation, installation, production scene generation or live-show change was performed.
