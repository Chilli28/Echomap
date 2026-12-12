# Proposed technical architecture

**Status: Concept / Proposed.** No Android components, models, or acoustic algorithms are implemented in this repository.

## Components and Android structure

Kotlin and Jetpack Compose would provide setup selection, capture guidance, comparisons, and reports. ViewModels would expose session state; bounded coroutines and audio buffers would keep DSP and inference off the UI thread. Capture, spatial modeling, inference, adaptive policy, and recommendations would remain separate components.

```mermaid
flowchart TD
    Goal["Recording purpose, equipment, budget, constraints"] --> UI["Compose UI and session ViewModel"]
    Room["Creator recording space"] --> Sensors["Phone microphone, camera, IMU"]
    Sensors --> Capture["Capture and capability controller"]
    UI --> Capture
    Capture --> DSP["DSP: FFT, features, quality checks"]
    Capture --> Map["Spatial model: confirmed plan and candidate setups"]
    DSP --> ML["ML: on-device sound classification"]
    DSP --> Adaptive["Adaptive policy: uncertainty and next measurement"]
    ML --> Adaptive
    Map --> Adaptive
    Goal --> Adaptive
    Adaptive --> Prompt["Repeat or compare a candidate, with reason"]
    Prompt --> UI
    UI --> Room
    DSP --> Optimizer["Recording Position Optimizer: eligible evidence comparison"]
    ML --> Optimizer
    Map --> Optimizer
    Goal --> Optimizer
    Adaptive --> Optimizer
    Optimizer --> Coach["AI Setup Coach: evidence rules and general guidance"]
    Coach --> Report["Dashboard, alternatives, confidence, before and after"]
    Report --> UI
    Coach -.-> LLM["Optional LLM: approved findings into explanations"]
    LLM -.-> Report
    DSP --> Store["Local profiles, measurements, versions, provenance"]
    Map --> Store
    Report --> Store
```

The [PNG workflow](../assets/concept-diagram.png) shows the same creator decision loop. Actual DSP measurements, ML inferences, deterministic selection, and optional generated wording have distinct responsibilities.

## Sensor integration and spatial model

| Resource | Proposed use | Compatibility boundary |
| --- | --- | --- |
| AudioRecord | Timestamped PCM and capture-route metadata | Runtime permission, supported formats, interrupted-capture handling |
| AudioTrack | Optional controlled sweep playback | Stretch only; passive mode if unsupported or unsuitable |
| CameraX | User-assisted scan, surface annotations, candidate selection | Manual map if unavailable; preview alone does not reconstruct a room |
| ARCore, where supported | Pose-assisted mapping and optional overlays | Runtime capability/tracking checks; no required depth sensor |
| IMU | Motion flags and orientation metadata | Standalone inertial integration is not reliable room positioning |

A 2D plan would store approximate boundaries, user-labeled visible surfaces, obstacles, and setup candidates with position uncertainty. Each candidate would include source/performer positions, phone/microphone position, orientation, and equipment constraints. The MVP would use user-confirmed geometry; automatic reconstruction and interpolated spatial fields would be stretch work. Appearance would not establish material properties or absorption coefficients.

ARCore [Depth documentation](https://developers.google.com/ar/develop/depth) explains its use of motion and available depth sensors, with support constraints. Unsupported AR, tracking loss, or camera denial would return to manual positioning rather than invalidate passive audio use.

## Deterministic DSP and measurement boundaries

1. Capture PCM with device, route, sample rate, timestamps, position, orientation, and room conditions. Mark source and receiver separately.
2. Flag clipping, dropouts, motion, unstable conditions, and uncertain positioning. Analyze the original recording rather than denoise away the condition being surveyed.
3. Apply documented FFT windowing and filtering to derive spectra, band energy, digital RMS level, and temporal variation. Preserve units, processing versions, and repeat dispersion.
4. Form compatible observation groups. A change of route, gain behavior, orientation, occupancy, or source configuration may require a fresh baseline.
5. Send valid features to the optimizer and adaptive policy; send correctly preprocessed model inputs to ML.

| Quantity or conclusion | Evidence status and requirement |
| --- | --- |
| Digital level, spectra, temporal variation | **Measured**, within the device capture chain; not absolute sound pressure |
| Relative ambient contrast across candidates | Measured inputs, **estimated** comparative conclusion; requires comparable repeated captures |
| Sound category | **Estimated** by ML; not proof of source identity or direction |
| Reverberation / early reflection indicators | **Estimated**, stretch only after validated excitation, timing, decay or impulse-response analysis |
| Treatment outcome | **Simulated** if hypothetical; never presented as a measured benefit |

Uncalibrated levels would use dBFS, not dB SPL or dBA. A reference offset could support limited level calibration but would not correct frequency response. Device/route-specific frequency correction would need appropriate reference equipment and validation. Cases, handling, microphone obstruction, and orientation would remain relevant.

AGC, suppression, and vendor processing can distort spatial comparisons and decay estimates. The controller would check unprocessed-source support, request an appropriate capture mode, and retain known processing state. Android's [recording guidance](https://developer.android.com/media/platform/mediarecorder) describes source checks and fallback behavior. Selecting a source does not prove calibration or eliminate all device uncertainty.

Ambient capture alone cannot measure early reflections, RT60, intelligibility, or recording fidelity. Optional repeatable speech/instrument trials could provide creator comparisons, but source variability must be acknowledged and they would not become calibrated room-response measurements.

Controlled sweep analysis would be experimental stretch work: AudioTrack playback plus AudioRecord capture, validated synchronization and deconvolution, usable frequency bands, and adequate signal-to-noise and decay range. Phone-speaker bandwidth, distortion, direct coupling, and playback processing limit interpretation. Moving the phone changes both speaker and microphone geometry; comparisons would document that configuration and not attribute every response difference to receiver position. Known fixed-source trials would be needed to isolate that question. Playback would be conservative, user-controlled, and cancellable. No perfect or professional-grade RT60 is promised.

For methodological context, Room EQ Wizard documents [sweep measurements and timing references](https://www.roomeqwizard.com/help/help_en-GB/html/makingmeasurements.html) and [RT60 estimates from impulse-response decay](https://www.roomeqwizard.com/betahelp/help/html/graph_rt60.html). These are established analysis workflows, not evidence that EchoMap or an arbitrary phone can reproduce their results.

## ML and optional LLM

A suitable licensed LiteRT/TensorFlow Lite-compatible classifier would infer broad sound categories from waveform or model-matched log-mel features. ML could support scene interpretation or pattern recognition only for validated tasks. It would not replace DSP calculations or infer absorption properties from arbitrary imagery. Model, classes, training-domain suitability, preprocessing, and resource use remain open decisions. LiteRT provides [on-device inference](https://developers.google.com/edge/litert/overview), not proof of acoustic-model accuracy.

Scores would remain separate from calibrated probabilities. Unknown-input tests and abstention thresholds would prevent forced labels; validation would use representative phone recordings. Local rules and templates would combine classifier suggestions with actual measurements to provide AI-assisted coaching offline.

An optional LLM would receive only approved findings, evidence IDs, constraints, allowed actions, and uncertainty. It could phrase explanations but would not calculate measurements, override abstention, or introduce treatments unsupported by the evidence rules. A future cloud explanation option would require opt-in and minimal structured data; the full core flow would work without a cloud API.

## Adaptive measurement policy

The session would maintain valid and rejected observations, coverage, repeat dispersion, unresolved questions, and the current candidate comparison. Proposed actions would include repeating a questionable capture, measuring an uncovered feasible setup, retesting a close competitor, or checking a user-confirmed environmental change.

**priority = quality-repair value + decision-uncertainty value + coverage value − user effort**

The MVP would use normalized, versioned heuristic weights, not a claim of validated information gain. Decision-uncertainty value would favor a measurement likely to clarify a tie or distinguish a persistent spatial pattern from changing background conditions. Capture compatibility gates would precede scoring. Purpose and user constraints would filter infeasible candidates rather than force physically unsupported conclusions.

After each capture, the policy would update evidence, rerun comparison, and rescore actions. Each prompt would expose its reason. The policy would stop when eligible comparisons are sufficiently stable under configured repeat/dispersion criteria and no high-priority action remains, or when the user/session budget stops it. Thresholds require validation. It could explicitly conclude that evidence is insufficient; stopping would not certify an optimal room setup.

## Recording Position Optimizer and AI Setup Coach

The optimizer would compare only shared, eligible metrics and disclose missing ones. Purpose-specific weights would be explicit user-adjustable preferences, not scientifically established audio-quality scores. The passive MVP would rank ambient conditions and setup feasibility; reverberation and reflection criteria would remain **not assessed**. Differences within repeat dispersion would yield ties or inconclusive comparisons. No missing metric would receive an invented value.

A recommendation would identify the supported choice among tested candidates and alternatives. Microphone distance and wall-clearance experiments would initially be general guidance informed by user-confirmed layout and equipment. Orientation advice would need matched trials, not inferred source direction. External microphone suitability would require the creator to validate with that microphone; phone surveys do not reproduce its polar pattern or recording chain.

The coach would combine purpose, equipment, budget, measured features, and quality gates using curated rules. Every action would be labeled evidence-linked or general guidance and include rationale, assumptions, and a reassessment step. Optional purchases would respect budget without invented prices. Simulations would use separate assumed inputs and outputs; no physics-accurate treatment prediction is part of the MVP.

## Persistence, reporting, and future modes

A local Room database would retain goals, equipment, budget, geometry, candidate configurations, features/units, quality flags, source/receiver metadata, device/route/calibration state, model/policy versions, and evidence-linked findings. Before/after reports would require matched configurations and document changes and confounders. They would not assert causation from unmatched captures.

Bundled models, comparison policies, rules, and templates would support offline capture through final report. Audio retention would be optional and explicit in app-private storage; camera frames would not be retained by default. Users could delete profiles. Latency, power, thermal load, and target iQOO compatibility would require device testing.

Future meeting-room, home-theatre, theatre-seat, and educational modes could reuse evidence storage and mapping with distinct policies and validation. Theatre-seat ranking would require venue-level or multi-position data; one phone recording is insufficient. These extensions would not expand the creator MVP.

[Repository overview](../README.md) · [Product concept](concept.md) · [Feasibility](feasibility.md)
