# Product concept

**EchoMap — Adaptive Acoustic Intelligence**  
**Status: Concept / Proposed · Round 1 idea submission**

## Problem and audience

People often describe a room as “noisy,” “echoey,” or “hard to hear in” without knowing whether to investigate background noise, seating position, or reflective surfaces. Those descriptions are useful starting points but do not establish an acoustic diagnosis.

| Initial user | Scenario | Decision EchoMap would support |
| --- | --- | --- |
| Teacher or classroom coordinator | Speech is harder to follow in some seats | Compare locations and investigate competing noise |
| Meeting-room manager | Conversations are tiring or distracting | Check repeatable patterns and trial a practical change |
| Small studio operator | Listening conditions vary across the room | Compare positions before purchasing treatment |

The initial focus is small indoor spaces and relative comparisons within a session. Sound isolation certification, hearing-safety assessment, and professional studio commissioning are outside scope.

## Proposed journey

1. **Set a goal.** Choose a room and describe the concern, such as distracting noise during lessons.
2. **Establish a map.** Sketch a room outline and mark listening areas, doors, and windows. Camera assistance and AR positioning would be optional enhancements.
3. **Take a baseline.** Follow prompts to hold the phone still, keep its microphone unobstructed, and capture ambient audio. Record occupancy and relevant room conditions.
4. **Review quality.** EchoMap would flag clipping, movement, unstable background conditions, and uncertain positioning. A poor sample would trigger a repeat rather than a stronger claim.
5. **Follow the next useful step.** The app would suggest a specific location or repeat and explain what question that measurement could answer.
6. **Review the diagnosis.** See observations, likely explanations, conflicting evidence, and unresolved questions on a simple spatial view.
7. **Try an intervention.** Choose a reversible action and, in a later comparison feature, repeat the same protocol under comparable conditions.

## Adaptive Acoustic Intelligence

The core differentiator is **choosing what to measure next based on uncertainty**. A fixed tour collects points in a preset order. EchoMap would instead consider the quality and coverage of existing observations, disagreements between them, and the effort required for another sample.

**Illustrative classroom investigation:**

- An initial sample suggests machinery-like noise, but classification is uncertain.
- The system requests a repeat at the same point to check whether the pattern persists.
- If it persists, it asks for a comparison nearer a suspected boundary and at an interior listening position, keeping phone orientation and room conditions comparable.
- If observations support a spatial difference, it presents that pattern. It does not claim the phone has located a source or proven transmission through the boundary.
- It suggests checking a plausible source or making a reversible seating change, then measuring again. If evidence conflicts, it requests clarification or reports an inconclusive result.

The future MVP would use a transparent scoring policy, not a trained reinforcement-learning agent. The [architecture](technical-architecture.md) describes selection and stopping rules.

## Experience and proposed features

The primary screen would show a room plan, measured points, quality indicators, and one next action. A prompt such as “Repeat here: the last sample changed substantially” would connect guidance to a reason. Users could skip inaccessible locations or stop at any time.

Spatial color would describe only the selected metric. Unsampled areas would remain blank in the MVP. Future interpolation would be labeled **estimated**, with sparse coverage visible rather than hidden by a smooth heatmap.

Every result would use a consistent evidence vocabulary:

| Label | Meaning | Example |
| --- | --- | --- |
| **Measured** | A quantity derived directly from a recording, with units and capture conditions | Digital RMS level in dBFS |
| **Estimated** | An inference or approximation with assumptions | Likely sound category or interpolated spatial value |
| **Simulated** | A hypothetical outcome under explicitly chosen assumptions | Possible effect of assumed added absorption |

Confidence would combine separate views of capture quality, spatial coverage, and inference reliability. Early confidence labels would be heuristic indicators, not calibrated probabilities of correctness. “Insufficient evidence” would be a normal outcome.

Recommendations would include supporting observations, a plausible explanation, an inexpensive action, and a way to reassess it. EchoMap would avoid guaranteed improvement percentages or treatment prescriptions unsupported by measurements. Complex or persistent problems would warrant professional evaluation.

## Expected benefits and boundaries

EchoMap aims to make room investigation more understandable, reduce unstructured sampling, and help users prioritize practical experiments. No user study or efficiency improvement has been demonstrated.

The concept assumes user permission, accessible measurement points, and reasonably stable conditions during comparisons. Speech intelligibility cannot be established from an ambient spectrum or sound-category label alone. Reflective material appearance does not establish absorption coefficients. Moving people, microphone processing, phone orientation, and inaccurate maps can all undermine interpretation.

The proposed experience would process sound locally, avoid retaining raw audio by default, request camera use only when needed, and allow deletion of room profiles. It would not require recording or transcribing conversations.

[Repository overview](../README.md) · [Technical architecture](technical-architecture.md) · [Feasibility](feasibility.md)
