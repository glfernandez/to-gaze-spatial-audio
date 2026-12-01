# Audio generation work map and developer coordination

Version 1.2 · Updated 2026-12-02 · Evidence snapshot 2026-12-02 · Documentation and bounded research planning.

The programme destination is human-led, source-grounded theatrical sound design: script and direction → whole-play sonic framework → scene/beat design → concrete sound briefs → alternative audio takes → human audition and refinement → approved assets → rehearsal → dependable offline performance.

This packet supplements the existing Master Roadmap v0.1 and Wayfinder crosswalk. It does not replace them, accept a research phase, or authorize product implementation. The founder has approved coordinating two specialties through one shared plan. Neither developer's uncompleted deliverables are marked complete here.

## Start here

- [Bounded work packets](work-packets.md): the next audio tasks and the research developer's repair handoff.
- [Handoff and resources](handoff-and-resources.md): common brief fields, capability mapping, return receipts, public sources, and change rules.
- [Runtime audit](B-GEN-01-runtime-report-v1.md): historical pre-download B-GEN-01 evidence; the current task board records the subsequent authorized download and partial render proof.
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

Existing generic rain, tick and chime prototypes were procedural. The founder subsequently authorized exactly three pinned official MLX files, all now downloaded and hash-verified. Stable Audio Small SFX produced its first generic non-production test: 9 seconds of requested enclosed-room ambience, 44.1 kHz stereo PCM16, seed 2026120201, eight pingpong steps and CFG 1.0. The official CLI call took 3.62 seconds; outer process supervision took 5.46 seconds. No pre-PCM sample exceeded full scale; the written peak was -31.93 dBFS. The quiet level is preserved without normalization. Listening and artistic suitability remain pending.

The MLX allocator stage peak was 1.67 GiB; host RSS plus that peak was conservatively 2.69 GiB (shared memory may be counted twice). The isolated workspace plus new local review copies used about 7.77 GiB, below the 8 GiB cap. Before the second, door-effect test, resource preflight failed; follow-up macOS pressure readings were level 2 despite disk remaining within limits. No second model process was launched and further inference stopped. Resume that one pending test only when OS pressure is normal and all original guards pass. No claim is made that the room test caused system-wide pressure. No additional weights, encoder or adapters were authorized or downloaded.

A-REPAIR-01 was explicitly dispatched to the existing research developer at the founder's request. Its adoption and delivery remain unconfirmed here. Whole-play reconciliation previously failed and its dependent scene draft remains invalid. The four repair artifacts are still prerequisites for scene design. B prepared a code-backed capability draft, but final mapping awaits A's schema and interface review. A separate music pilot remains parked.

The shared checkpoint is the reviewed repair package, agreed interface, completed generic engine proof and actual audition. Private artistic text stays local. The generic WAV and full measured manifest were copied and hash-verified in the designated local review folder; no audio was uploaded by this documentation update. See the task board for the partial result and exact next dependency.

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

The master work sequence, owner boundaries and acceptance criteria are ready. Detailed implementation contracts still need deriving and testing: A's source/evidence and brief validator; B's provider mapping and offline generation receipt; then their shared integration contract. No working end-to-end pipeline is claimed. Product implementation remains behind G0.

This update records the explicitly authorized three-file download and one offline generic test. The second test stopped at its resource gate. No product implementation, installation, production scene generation or live-show change was performed.
