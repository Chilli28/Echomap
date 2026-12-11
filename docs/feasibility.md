# Feasibility and future prototype plan

**Status: Concept / Proposed · Round 1 evaluates the idea only.** No Android implementation, accuracy study, benchmark, or user test has been completed here.

## Achievable demonstration scope

A future hackathon prototype should demonstrate one complete investigation in a small room, using one primary Android device and a fallback device if available. Scope would depend on team size, event duration, and device access; the sequence below is a priority order, not a delivery guarantee.

| Minimum viable product | Evidence a future demo should show |
| --- | --- |
| Manual 2D room plan and labeled points | Each observation attached to an explicit location |
| AudioRecord passive capture and deterministic DSP | Real spectra, digital levels, clipping and movement flags |
| Small on-device sound classifier | Actual inference with uncertainty and abstention; supported classes stated |
| Adaptive measurement policy | A poor sample triggers a repeat; new valid evidence changes the suggested point |
| Evidence-linked findings and curated recommendations | Every suggestion traces to observations and includes limitations |
| Local room-profile storage and template explanations | Core flow works without a cloud API |

If classifier validation cannot be completed, demonstrate DSP and adaptive guidance honestly as a partial prototype. Do not substitute hardcoded classes while claiming working ML. Relative observations and transparent next-step selection are more achievable than calibrated sound-level or reverberation claims.

## Stretch features

- Camera-assisted layout and ARCore positioning with tracking-quality checks.
- Controlled AudioTrack excitation and exploratory room-response estimates on validated devices.
- Explicitly estimated spatial interpolation with coverage and uncertainty overlays.
- Before/after comparison with matched positions, orientation, capture route, and documented room conditions.
- Simplified what-if simulations with editable assumptions and no claimed improvement guarantee.
- Optional generative explanations constrained to approved findings.

## Compatibility and accuracy constraints

The minimum flow would require microphone access and supported local audio capture. Camera denial, missing ARCore, or unavailable Depth support would fall back to manual mapping. Speaker excitation would remain optional. Actual support must be tested on the chosen iQOO model rather than inferred from brand or marketing specifications. The [architecture](technical-architecture.md) links official platform documentation.

**Calibration is a prerequisite for absolute claims.** Raw digital amplitude is not sound pressure. A reference-level offset alone does not correct microphone frequency response; correction must account for device, route, orientation, and applicable frequency range. Uncalibrated comparisons would use compatible settings within a session and disclose possible processing differences. Even those comparisons need repeatability checks.

Phone speakers are not calibrated broadband sources. Insufficient output at some frequencies, speaker/microphone coupling, and background noise may prevent a usable decay measurement. RT60 should be omitted from the MVP. Later estimates would require a validated protocol, sufficient signal-to-noise and decay range, and comparison with suitable reference equipment; no professional-grade accuracy is promised.

## Risks and mitigations

| Risk | Consequence | Proposed mitigation |
| --- | --- | --- |
| AGC or undocumented audio processing | Apparent spatial changes may be capture artifacts | Check available capture modes, record configuration, flag uncertainty, limit comparisons |
| Ambient noise, occupancy, or motion changes | Samples become incomparable | Capture context, check stability, repeat measurements, show dispersion |
| Microphone response and orientation vary | Spectral bias and misleading level differences | Standardize handling; validate devices and routes; avoid unsupported absolute units |
| Classifier encounters unfamiliar sound | Incorrect cause suggestion | Validate representative recordings; abstain; retain alternative explanations |
| Sparse samples or position drift | False precision in a heatmap | Show measured points first; retain position uncertainty; offer manual correction |
| Policy selects redundant points | Extra effort without useful evidence | Explain each step, allow skip/stop, compare against a fixed sampling route |
| Recommendation implies causation | User buys ineffective treatment | Link evidence, state assumptions, favor reversible trials, escalate complex cases |
| Audio privacy or device resource load | Reduced trust or an unusable session | Local features by default, explicit retention, short sessions, device profiling |

Capture quality, spatial coverage, and inference reliability should be reported separately. Early confidence indicators would be heuristic, not validated probabilities.

## Genuine implementation versus illustrative material

**Implement genuinely in a future MVP:** capture, quality flags, DSP features, point storage, on-device inference if validated, candidate scoring, and changing next-step prompts. A future demonstration should show both a successful observation and an inconclusive or rejected one.

**May be mocked if clearly labeled:** an AR walkthrough, a polished future report, and hypothetical treatment scenarios. Display “Illustrative mockup — not measured” on such material. Synthetic inputs used to exercise a policy should be identified as synthetic, never presented as room recordings. Keep mocked screens separate from evidence produced by the live capture path.

**Defer:** professional SPL certification, robust RT60 estimation across phones, full 3D acoustic simulation, automatic material-property recognition, and guaranteed source localization. EchoMap would not replace professional acoustic equipment or establish regulatory compliance.

## Phased plan and validation gates

1. **Round 1 — concept submission.** Deliver these documents and the workflow diagram. Identify open assumptions without claiming implementation.
2. **Capture baseline.** Build the manual map, real audio capture, quality checks, DSP, and local storage. Verify repeatability at a stationary point and correct behavior on denied permissions or interrupted capture.
3. **Adaptive investigation.** Implement candidate scoring and evidence-linked recommendations. Replay labeled synthetic scenarios and then collect consented real-room sessions. Check whether prompts address poor samples and spatial gaps; compare effort and coverage against a fixed route without claiming superiority before evaluation.
4. **On-device interpretation.** Select a licensed model and validate supported classes on representative phone recordings. Record errors, unknown-input handling, and latency on the target device. Require actual offline inference before calling the AI portion functional.
5. **Pilot and extend selectively.** Evaluate a classroom or meeting room with permission. Use suitable reference instrumentation and acoustic expertise before introducing calibrated metrics. Profile device resources, assess recommendation usefulness, and add AR or active measurements only if validation supports them.

Evaluation would separate **measurement repeatability**, **classification quality**, **guidance usefulness**, and **user understanding**. Targets and protocols must be defined before testing; this repository reports no numerical results. The potential impact is a more accessible first investigation and better-informed intervention trials, which remains to be demonstrated.

[Repository overview](../README.md) · [Product concept](concept.md) · [Technical architecture](technical-architecture.md)
