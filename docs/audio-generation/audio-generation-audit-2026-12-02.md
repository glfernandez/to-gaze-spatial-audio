# Audio Generation Audit and Engineer Handoff

Audit date 2026-12-02. B audio-generation R&D, coordinated with A research and architecture. The engineer can reuse verified research components. A complete scene-to-audio pipeline and an artist-approved sound pack do not yet exist.

## Acceptance conclusion

Accept the generic procedural and Stable engine outputs as bounded technical proof. Reuse contract1.2, the proposed-brief builder and current synthetic mapping as tested prototypes. Keep scene content, review/rights decisions, lineage adoption and actual procedural rendering open. No research-phase exit, production release or model-quality approval is claimed.

## Current sequence

| Step | Stage | Implemented artifact | Actual state |
| --- | --- | --- | --- |
| 1 | Candidate research | report.md and capability catalogue | Discovery and proposed taxonomy; early survey not revalidated as current model advice. |
| 2 | Generic procedural audio | baseline + revised generators and 8 WAVs | Measured generic files; no scene-approved design. |
| 3 | Music pilot | Retained Magenta resources | Parked after reported MLX import failure; no successful music output verified. |
| 4 | Stable source and MLX bundle | 6 source/runtime files plus pinned official code | All six model hashes and six critical code hashes match recorded official metadata/pins. |
| 5 | Offline generic neural render | room and door launcher/supervisor | Two completed historical runs; current files independently rechecked; no new inference. |
| 6 | Technical QC and review copies | 10 WAVs total, 7 copied review WAVs | Hashes and PCM metadata rechecked; artistic acceptance absent from records. |
| 7 | Whole-play and S1 research | A framework, direction v3, saved proposed brief | Framework/direction structurally valid; brief rights_unknown; reviews proposed. |
| 8 | Lineage and acceptance | Additive A lineage module | 12 tests pass; not wired into real chain or B adapter; five seam findings reproduced. |
| 9 | Brief to provider mapping | B dry_run_handoff_v2.py | 15 tests pass; synthetic generated route only; no executable renderer command. |
| 10 | First real route | S1 procedural route assessment | Proposed plan only; no executable S1 synthesis recipe, stems or take set. |
| 11 | Candidate sound pack | Per-brief takes, edits and manifest | Missing reusable implementation; generic proof packaging is limited to room/door. |
| 12 | Artistic selection and show use | Audition, revisions, cue/rehearsal acceptance | No recorded completed scene loop; production and playback work remain later. |

## Verification results

B independently reran seven current suites: 146 test invocations, all passing. This includes 15 B mapping tests and 131 A current-contract, selector, bank, builder, saved-brief and lineage tests. The historical Bv1 suite has twelve errors because its pinned upstream file changed; it is retained history, not the current test target. A separately reports 228 invocations across thirteen historical/current suites. Those counts overlap with B's checks and must not be added as independent coverage.

Six Stable source/runtime files and six pinned critical runtime files match their recorded hashes; the official checkout is clean at revision 4007b6f2987bcb760626c2b4ae3e3541753984e9. Optimized model revision is 30cb2644da54bfa63275d1bc7f1fa67fc718680f. Source-to-optimized numerical parity was not established. Retained Magenta files are inventoried, but their official hash comparison was not renewed.

Ten WAVs exist: three baseline procedural, five revised procedural, and two Stable generic tests. All eight procedural checksum-manifest entries and both neural manifest hashes match. All seven designated WAV review copies match. Neural output is 44.1kHz stereo PCM16: room nine seconds, door three seconds. Historical CLI times are about 3.62s and 1.38s respectively; both used eight steps and CFG1. The room peak is -31.93dBFS, the door -0.99dBFS, with zero full-scale rail samples. The largest historical conservative host-plus-MLX peak is about 2.98GiB; it may double-count unified memory and is not a full physical-footprint trace. Current file checks do not establish semantic or artistic suitability.

No listening result is recorded for the neural takes. No actual scene audio, accepted cue asset, full Scene1 pack or venue-approved output was found in the checked scope. Generic procedural delivery differs: revised files are 48kHz mono, while the proposed real brief declares 44.1kHz stereo. An actual route-specific writer/recipe is still needed.

## Reproduced interface gaps

Five probes expose missing integration coverage despite passing component suites:

1. B accepts a synthetic chain with no additive lineage; the lineage gate rejects it.
2. An additive parent-reference field passes the upstream contract but B's exact dictionary comparison rejects it.
3. The combined lineage path accepts a synthetic framework marked reviewed without binding its review to a subject hash.
4. Changing only direction review metadata leaves the additive content check clear but makes the legacy gate stale.
5. The saved real proposed brief carries provenance outside the inner document, while the lineage gate reads inside; its direction and brief lack lineage blocks.

A's audit addendum confirms the framework-binding and actual-record omissions locally and records the other three B findings. These findings were recorded without silently modifying code or approvals.

## Prioritized engineer work order

| ID | Priority | Owner | Required result |
| --- | --- | --- | --- |
| G01 | high | Engineer + A + B | Lineage is optional on the current B path and missing from the actual inner scene documents. Provenance exists only in the outer proposed-brief record. |
| G02 | high | Engineer + A + B | Two hashing regimes conflict; changing review metadata preserves the additive content hash but invalidates the legacy parent seal. Framework review is not bound to a subject hash. |
| G03 | medium | B + Engineer | Exact dictionary equality rejects an additive parent_direction.content_sha256 field that the upstream contract accepts. |
| G04 | high | Engineer + B | B mapping accepts synthetic fixtures only and returns no executable command. Neural launcher accepts only two hardcoded generic jobs. |
| G05 | high | B | First real cue is deliberately procedural. Existing generic generators do not implement this brief, its declared stems, spectrum, loop treatment or delivery format. |
| G06 | high | Founder or designer + producer; Engineer records | Framework, direction and brief remain proposed; rights_unknown is the saved brief validation failure. No operation-specific rights basis is recorded. |
| G07 | high | B + designer | No recorded audition or artistic acceptance for any audited neural take; quality, scene fit and sound-family coverage remain unproven. |
| G08 | medium | B | Prompt mapping is a narrow exact-string allowlist; token-length gate is absent. Official text encoder truncates at 256 tokens. Prose exclusions are not negative conditioning. |
| G09 | high | B + Engineer | Resource supervisor counts workspace plus Stable review folder only; later Scene 1 and flat procedural review copies lie outside that sum. Current OS pressure is level2. |
| G10 | medium | B + Engineer | Packaging scripts handle one fixed proof sequence and mutate current manifests; no reusable multi-cue candidate pack, edit/stem lineage or listening decision manifest exists. |
| G11 | medium | Engineer + A + B | Current test suites pass but miss the five reproduced seams. Historical Bv1 tests now error under default discovery; some A fixtures leak file handles. |
| G12 | medium | Engineer + A + B | Active code lives in scratch with absolute machine paths. The public draft PR contains documentation, not an installable pipeline. Summaries describe old blockers and missing earlier artifacts. |
| G13 | high | A + designer | Research uses one script, capped note text, a thin framework and page-level beats. Model stated flags/page-range checks do not prove claim correctness or artistic usefulness. |
| G14 | medium | B + producer | Early candidate survey mixes model families and historical licence/runtime claims. Retained Magenta has no successful WAV or newly verified official hash comparison. No exhaustive model/quality comparison exists. |
| G15 | medium | Engineer + A + B | There is no single orchestrator, review recorder, full scene loop, rehearsal handoff or reliable live-playback integration. R4 and later development gates remain open. |

## Sequence for closing the first scene loop

First unify the envelope, hashes and bound reviews, and add regression coverage for all five seams. Migrate the existing S1 proposal and its lineage without changing its creative decisions. Then complete real-input route dispatch and the deliberately procedural synthesis recipe. The first candidate scope must state duration, variation, controls, stems and measurable checks. Record actual creative acceptance and the operation-specific rights basis before a scene render. Return a small versioned take pack for audition; let the designer select, revise, combine, reject or choose silence. Expand scenes and model comparisons after that loop yields usable evidence.

A owns research grounding, beat/action granularity and interpretation. B owns provider/recipe controls, render/QC evidence and asset packaging. The receiving engineer owns canonical integration, the stage manifest, configuration and restart behaviour. The designer and producer own creative and rights decisions. No new engineer contact was supplied, so the handoff is delivered as files for the founder to pass on.

## Resource and operation boundaries

The B pilot envelope remains 8GiB of new storage, at least 30GiB free disk, a 12GiB additional-runtime target and one heavy model at a time. The audit counts the B workspace, Stable review copies, later Scene1 review copies and flat procedural review WAVs. The sampled total is about 7.760GiB with about 95.5GiB free. OS memory pressure was level2, so rendering is currently blocked by the existing guard; the audit attributes no cause. Future guards must count all new destinations rather than the legacy supervisor's narrower review folder.

Audit work used hashes, file/PCM inspection, tests and synthetic probes. No model inference, downloads, installation, scene rendering, artistic acceptance, rights approval, cache deletion or product implementation occurred. Retain failed and superseded outputs as history. Code and model licence evidence is inventoried separately; file presence does not settle production clearance.

## Handoff contents and limits

The local private handoff includes exact file locations and hashes, reproducible audit code, tests, model/code checks, WAV measurements, resource/dependency snapshots, prioritized gaps, both A audit packets and selected source snapshots. Models and virtual environments are referenced rather than copied. Private proposed artistic records remain in the local review packet. The shared copy excludes machine paths and private artistic values. Historical early reports and receipts must be read at their recorded dates; the current index is this audit.
