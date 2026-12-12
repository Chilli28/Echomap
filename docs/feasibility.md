# Feasibility and future prototype plan

**Status: Concept / Proposed · Round 1 idea submission.** No application, classifier validation, acoustic benchmark, or creator study has been completed.

## Credible creator MVP

The future hackathon demonstration would cover one creator room and a small number of feasible setups—for example, two or three, as a proposed scope rather than an evaluation result. Priorities below are not a delivery guarantee; event duration, team capacity, and device access remain unknown.

| MVP capability | Genuine behavior to demonstrate |
| --- | --- |
| Purpose and constraints | Select talking-head, voiceover, podcast, singing, or instrument recording; enter equipment and budget |
| Simplified spatial representation | Camera-assisted, user-confirmed outline and setup markers; manual fallback |
| Ambient audio survey | Real AudioRecord capture, FFT features, digital levels, temporal variation, and quality flags |
| Recording Position Optimizer | Compare eligible repeated observations across candidates; show a supported choice, tie, or insufficient evidence |
| Adaptive guidance | Rejected samples trigger repeats; uncertainty changes the suggested next measurement |
| AI Setup Coach | Actual validated on-device classification combined with evidence rules and separately labeled general guidance |
| Confidence-aware dashboard and report | Goal, setup map, measurements, alternatives, placement suggestions, and evidence limits |
| Local persistence and remeasurement | Offline profiles and basic before/after tables when matched observations exist |

The MVP would support the purpose choices through explicit priorities and constraints, while validating the first demonstration around a simple spoken-word creator scenario. It would not claim equal validation across multi-person podcasts, singing, and all instruments.

A passive survey can support **background-condition comparisons**. It cannot establish the best overall recording sound or quantify reflections. The dashboard would show those criteria as **not assessed**, and ask users to trial the actual microphone setup before relying on broader placement advice.

## Stretch scope

- AR overlays, pose-assisted placement, and more advanced room reconstruction.
- Controlled AudioTrack sweeps and validated reverberation or early reflection indicators.
- Acoustic intervention simulation with declared assumptions and sensitivity, not physics-accurate prediction.
- Multiple cooperating phones, requiring clock synchronization, device-response handling, and known source/receiver geometry.
- More sophisticated spatial analysis or interpolation with visible uncertainty.
- Optional generative explanations constrained to approved findings.

Exact material recognition, professional calibration across arbitrary phones, perfect RT60, and guaranteed audio-quality gains are not commitments. Professional acoustic measurement equipment remains necessary for qualified assessments.

## Technical risks and mitigation

| Risk or unresolved assumption | Effect | Proposed mitigation |
| --- | --- | --- |
| AGC or undocumented processing | Ambient differences may reflect capture behavior | Check supported sources; retain settings; repeat samples; mark incomparable data |
| Microphone response, case, orientation, or route changes | Biased spectral and level comparisons | Standardize handling and route; validate target devices; avoid unsupported absolute units |
| Noise or source variability between captures | False position preference | Record conditions, repeat close candidates, track dispersion, allow inconclusive ranking |
| External microphone differs from phone | Survey recommendation may not transfer to a final recording | Label general guidance; confirm with the actual microphone and source arrangement |
| Camera geometry or pose uncertainty | Incorrect placement or false precision | User-confirmed map, uncertainty, manual fallback; no assumed material properties |
| Classifier domain mismatch | Incorrect source or scene suggestion | Representative validation, supported classes, unknown-input tests, abstention |
| Ranking weights obscure trade-offs | An arbitrary winner appears authoritative | Show per-metric comparisons, missing criteria, purpose preferences, and ties |
| Budget advice lacks local price data | Unrealistic purchase suggestions | Prefer no-purchase trials; use user-entered budgets and resources; avoid invented prices |
| Privacy, latency, or battery constraints | Low trust or unusable sessions | Local features by default, optional retention, bounded captures, real-device profiling |

**Calibration:** digital RMS in dBFS is not SPL. A reference offset does not correct frequency response. Absolute SPL/dBA claims would require appropriate calibration, frequency/route validation, and reference comparison. Even uncalibrated relative differences require compatible gain and repeatability checks.

**Speaker limitations:** phone bandwidth, nonlinear response, direct coupling, timing, and background noise can make room-response extraction unreliable. Moving a phone moves source and receiver together. Later active analysis would need a validated configuration and usable decay range; the passive MVP would omit RT60 and early-reflection measurements.

**Evidence labels:** **Measured** values come from recordings with units and conditions; **Estimated** values include ML interpretations and candidate rankings; **Simulated** values describe hypothetical outcomes under stated assumptions. Simulations would remain outside the MVP.

**Confidence:** capture quality, coverage, and inference reliability would remain separate. Early labels are heuristic, not calibrated probabilities or guarantees. A clear “insufficient evidence” result is part of the product.

## Genuine implementation versus illustrative material

Implement capture, features, mapping, comparison rules, adaptive prompts, local persistence, and evidence-linked reports genuinely in a future prototype. On-device inference must actually run and be validated before calling the AI portion functional. If model validation is incomplete, demonstrate a partial DSP-and-guidance prototype and state the missing ML capability.

AR walkthroughs, future multi-phone views, and hypothetical treatment scenarios may be mocked only with a visible **Illustrative mockup — not measured** label. Policy tests can use explicitly labeled synthetic data. A mock screen must not masquerade as a live result. Before/after numbers must come from actual compatible captures; empty report sections should remain empty until those captures exist.

## Proposed phases and validation gates

1. **Round 1 concept.** Present this creator-first workflow and its evidence boundaries. Resolve assumptions without presenting implementation as complete.
2. **Capture and spatial baseline.** Build purpose entry, CameraX-assisted manual mapping, passive capture, DSP, and storage. Check repeats at a stationary point, denied permissions, route changes, and interrupted capture on the chosen iQOO device.
3. **Candidate comparison and adaptation.** Implement eligibility gates, transparent preferences, ties, and next-step scoring. Exercise labeled synthetic cases, then consented real creator setups. Check whether unreliable evidence triggers repeats and uncertainty changes prompts. Compare with a fixed route before claiming efficiency gains.
4. **AI coach and report.** Select a licensed on-device classifier; evaluate representative recordings and unknown inputs. Trace every evidence-linked recommendation to observations. Verify the full local workflow without a cloud API and matched before/after handling.
5. **Creator pilot and selective stretch work.** Trial the actual microphone chain, collect user feedback, profile device resources, and assess whether users understand confidence. Add AR or active analysis only after the baseline works. Reference instrumentation and acoustic expertise would precede stronger calibration claims.

Evaluation would separate feature repeatability, classifier errors and abstention, candidate-ranking stability, usefulness of adaptive prompts, and creator understanding. Targets and protocols must precede tests. No numerical results, improvement percentages, or user traction are reported.

## Product assumptions and future boundaries

The creator need, preferred workflow length, equipment mix, budget sensitivity, and language requirements in India require research. Availability of a suitable classifier and comparable capture behavior on the target device remain technical assumptions. Phone-based ambient ranking may be useful without establishing a complete recording-quality ranking; that distinction must survive usability testing.

Meeting-room microphone placement, home-theatre listening/speaker placement, theatre-seat intelligence, and educational acoustic assessment would be later modes with separate data and validation requirements. Theatre-seat recommendations require venue-level or multi-position observations and spatial context, not one phone sample. None is an equal-priority MVP audience.

[Repository overview](../README.md) · [Product concept](concept.md) · [Technical architecture](technical-architecture.md)
