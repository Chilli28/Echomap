# Creator product concept

**EchoMap — Adaptive Acoustic Intelligence**  
**Status: Concept / Proposed · Round 1 idea submission**

## Audience and problem

EchoMap would help content creators improve an existing recording setup within their space, equipment, and budget. A new microphone does not remove room noise or establish where to record. The intended audience may lack the acoustic knowledge or resources to commission professional analysis.

| Primary user | Recording need | Decision to support |
| --- | --- | --- |
| YouTuber or Instagram / short-form creator | Talking-head video in a shared room | Compare acoustics alongside framing and available space |
| Podcaster | Repeatable spoken-word capture | Compare feasible participant and microphone arrangements |
| Voiceover artist | Quiet, consistent speech recording | Investigate background conditions and trial microphone placement |
| Independent musician or home recording enthusiast | Singing or instrument capture | Compare setups while retaining creative preferences |

India is an important intended market. Local processing, INR budget entry, and no-purchase suggestions would be initial design choices. Language support, equipment availability, and willingness to use the workflow need user research; no market-size or traction claim is made.

## Proposed creator journey

1. **Define the recording goal.** Choose talking-head video, voiceover, podcast, singing, or instrument recording. Enter microphone type and connection, participant or source positions, camera/framing constraints, available furnishings, budget, and practical restrictions.
2. **Scan and confirm the space.** Use CameraX imagery as a guide to trace approximate boundaries, mark major visible surfaces and noise-source hypotheses, and select a few candidate setups. The user confirms the map. Manual entry works without camera access. Ordinary imagery does not supply reliable absorption coefficients or perfect reconstruction.
3. **Survey candidate setups.** Hold the phone consistently and capture ambient audio. Record position, orientation, source/receiver arrangement, occupancy, and device settings. Optional repeatable trial recordings can help assess a proposed change but are not calibrated room tests.
4. **Follow adaptive guidance.** Repeat unreliable samples or investigate a candidate likely to change the decision. Each prompt states why it matters and accepts skip or stop.
5. **Use the Recording Position Optimizer.** Compare eligible evidence, trade-offs, and setup constraints. Recommend a tested candidate only when evidence supports it; otherwise show a tie, partial comparison, or insufficient evidence.
6. **Review the AI Setup Coach.** See actions grounded in measurements and separately labeled general acoustic guidance. Prefer reversible, no-purchase steps before optional treatment suggestions.
7. **Review the report and remeasure.** Keep the recommended tested position, alternatives, measurements, quality flags, confidence, microphone suggestions, and budget-conscious actions together. Before/after sections appear only after compatible repeat captures exist.

## Purpose-aware comparison

Purpose would change comparison priorities, not manufacture new measurements. Spoken-word modes could prioritize stable background conditions and consistent source-to-microphone arrangement; talking-head mode must also preserve framing. Podcast mode must account for multiple talkers and microphone pickup patterns. Singing and instrument modes would ask about the source and desired room character rather than assume the driest sound is always preferred.

The MVP would compare ambient spectra, digital RMS levels, temporal variation, and repeatability under compatible capture conditions. It would not infer recording fidelity, intelligibility, or reverberation from those features alone. Unsupported criteria would show **not assessed**. The [architecture](technical-architecture.md) defines eligibility and ranking.

A candidate is a **setup**, not merely a point: it includes the performer, phone or microphone position, orientation, and constraints. Phone-only surveys cannot predict an external microphone's frequency response, directivity, or recording chain. Placement advice for external equipment would remain general until checked with the actual setup. Orientation advice would require comparable controlled trials; a single microphone sample cannot locate a noise source direction.

## Adaptive Acoustic Intelligence

**Illustrative voiceover session:** A creator selects a desk setup and an interior setup. The desk capture has unstable noise. EchoMap would request a repeat there before treating the difference as spatial. If compatible repeats still differ, it could request another interior sample or a user-confirmed fan-on/fan-off comparison where practical. A sound-category suggestion alone would not prove that a fan caused the problem.

New evidence would update both the comparison and the next prompt. If the difference remains within repeat variation, the optimizer would present a tie and let space or framing constraints decide. If the session stops early, the report would retain uncertainty rather than force a winner.

This combines purpose-aware setup selection, evidence-driven sampling, and budget-aware coaching. It is the intended product differentiation, not a claim that sound meters, room analysis, or placement advice are new inventions.

## AI Setup Coach and final report

Each proposed action would carry one of two labels:

- **Evidence-linked:** identifies observation IDs, a supported finding, confidence limitations, an action, and how to check it. For example, investigate a user-identified device after a repeatable on/off comparison supports a contribution.
- **General guidance:** explains a plausible experiment without presenting it as a measured cause. Examples include trialing more distance from a nearby wall, adjusting microphone distance for its pickup pattern, or testing low-cost absorption at a suspected reflection point. The app would not claim it measured that reflection point from a photo or ambient spectrum.

Budgets would filter optional interventions without inventing prices or guaranteeing improvement. Available blankets, curtains, or other furnishings could be user-confirmed trial resources, not assigned assumed absorption performance.

The final report would include the goal and equipment; a map of tested setups; recommended and alternative positions; a measurement table with units and conditions; problem indicators and unresolved questions; separate confidence dimensions; microphone placement or orientation suggestions with evidence status; low-cost actions; and valid before/after observations. It would avoid a universal “audio quality” score. Unsampled areas would remain blank in the MVP.

| Evidence label | Meaning | Example |
| --- | --- | --- |
| **Measured** | Derived directly from a recording with documented units and conditions | Digital RMS level in dBFS |
| **Estimated** | An inference or approximation | Sound category, candidate ranking, or validated decay estimate |
| **Simulated** | A hypothetical result under declared assumptions | Future treatment scenario |

Capture quality, coverage, and inference reliability would be shown separately. Early confidence labels would be heuristic, not calibrated probabilities. Reverberation and early reflections would remain unassessed in the passive MVP; future indicators would need an appropriate validated protocol.

## Benefits, privacy, and assumptions

Expected benefits are a clearer recording decision, fewer arbitrary experiments, and better-informed spending. These remain hypotheses. The workflow assumes accessible candidates, permission to record, comparable conditions, and user confirmation of setup constraints. It would process locally, avoid retaining raw audio or camera frames by default, and allow profile deletion. Optional saved trial audio would require explicit choice.

## Future modes, after the creator workflow

| Future extension | Additional requirements |
| --- | --- |
| Meeting Room Optimization | Conference microphone placement, multi-talker speech capture, and acoustic-comfort validation |
| Home Theatre Optimization | Listening-position comparisons, speaker-placement assistance, and suitable excitation protocols |
| Theatre Seat Intelligence | Venue-level or multi-position acoustic data, venue information, and spatial coverage; a single phone recording cannot reliably rank theatre seats |
| Educational Spaces | Classroom noise, reverberation, and speech-intelligibility assessment using validated methods |

These would reuse profiles and evidence handling with different evaluation policies. They are not equal-priority hackathon audiences or part of the creator MVP.

[Repository overview](../README.md) · [Technical architecture](technical-architecture.md) · [Feasibility](feasibility.md)
