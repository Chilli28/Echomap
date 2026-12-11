# Proposed technical architecture

**Status: Concept / Proposed.** Components and algorithms below are design proposals; none is implemented in this repository.

## Android structure and component interactions

Kotlin and Jetpack Compose would provide the UI, with ViewModels exposing session state. Separate capture, analysis, inference, mapping, and policy components would keep device handling distinct from interpretation. Coroutines would move bounded processing off the UI thread; capture buffers would avoid unbounded audio retention.

```mermaid
flowchart TD
    Room["Room"] --> Sensors["Phone Sensors: microphone, camera, IMU"]
    UI["Compose UI and session ViewModel"] --> Capture["Capture controller and capability checks"]
    Sensors --> Capture
    Capture --> DSP["Acoustic Processing: deterministic DSP and quality checks"]
    Capture --> Map["Spatial model: manual plan or optional ARCore"]
    DSP --> ML["AI Interpretation: on-device sound classifier"]
    DSP --> Policy["Adaptive Measurement: rule-based selection"]
    ML --> Policy
    Map --> Policy
    Policy --> Guide["Next location or repeat prompt"]
    Guide --> UI
    UI --> Room
    Policy --> Diagnosis["Spatial Diagnosis: evidence and uncertainty"]
    Map --> Diagnosis
    Diagnosis --> Recs["Recommendations: curated rules"]
    Recs --> UI
    Recs -.-> Explain["Optional generative explanation"]
    DSP --> Store["Local room profiles and provenance"]
    Map --> Store
    Diagnosis --> Store
```

The overview [PNG](../assets/concept-diagram.png) presents the same investigation loop at product level. “AI Interpretation” is a classifier output; adaptive selection and recommendation rules need not themselves be ML.

## Sensor and hardware integration

| Component | Proposed integration | Fallback or constraint |
| --- | --- | --- |
| Microphone | AudioRecord PCM capture; inspect routes and supported formats | Stop gracefully on permission denial or unavailable input |
| Speaker | Optional AudioTrack excitation with explicit user control | Passive-only mode if unsuitable or unvalidated |
| Camera | CameraX preview to assist room setup | Manual room outline and point selection |
| AR | Optional ARCore poses tied to a room origin | Manual coordinates when unsupported or tracking is lost |
| IMU | Orientation and movement flags; AR tracking input | No claim of accurate position from standalone inertial integration |

Device, route, sample rate, orientation, and capture configuration would accompany every observation. CameraX preview alone would not reconstruct geometry. ARCore and Depth support would be checked at runtime; a dedicated depth sensor would not be assumed. ARCore's [Depth overview](https://developers.google.com/ar/develop/depth) documents its support constraints and use of available depth sensors.

## Audio processing pipeline: deterministic DSP

1. Capture a timestamped PCM window and associate it with a user-marked or tracked location. Flag motion and tracking loss.
2. Check clipping, dropouts, nonstationarity, and background conditions. Preserve the original signal for analysis; do not denoise away the noise being investigated.
3. Apply documented windowing and FFT analysis; derive band energy, digital RMS level, and temporal variation. Filtering or weighting would be explicit and versioned.
4. Aggregate repeat observations and retain dispersion, quality flags, and capture metadata. Compare only compatible configurations and conditions.
5. Pass model-specific features to inference and valid observations to the adaptive policy.

Microphone frequency response and sensitivity vary with device, case, orientation, and audio route. A single reference-level offset could support a limited level calibration but would not correct frequency response. Frequency correction would require an appropriate reference and device/route-specific validation. Without that work, display relative digital measurements such as dBFS, not dB SPL or dBA.

Automatic gain control (AGC), suppression, or other processing can distort relative comparisons and decay estimates. The capture controller would check unprocessed-input support, request a suitable source, and record known processing state. Uncertainty about vendor processing would remain a quality limitation. Android's [recording guidance](https://developer.android.com/media/platform/mediarecorder) describes unprocessed-source checks and fallback behavior; choosing a source does not establish acoustic calibration.

Phone-speaker excitation is stretch work. Limited bandwidth, nonlinear distortion, direct speaker-to-microphone coupling, playback processing, and timing uncertainty complicate room-response extraction. Any pilot would need conservative playback, user consent and cancellation, repeatability checks, and a validated synchronization/deconvolution method. Unsupported frequency bands would be excluded. Reverberation-time estimates would require adequate decay range above the noise floor; professional-grade RT60 would not be promised.

## ML inference and optional generative AI

A compact, appropriately licensed sound classifier compatible with LiteRT/TensorFlow Lite would consume its required waveform or log-mel features and return broad category scores. Features must match training preprocessing. Model selection, supported classes, licensing, phone-recorded validation data, and resource use remain open engineering decisions. LiteRT supports [on-device inference](https://developers.google.com/edge/litert/overview); this does not establish suitability of any particular acoustic model.

An abstention rule would handle weak, conflicting, or unfamiliar input. Classifier scores would not be treated as calibrated certainty or proof of a physical source. Before a user-facing confidence claim, validation would assess class errors and calibration on representative rooms and devices.

Optional generative AI could turn approved structured findings into plain-language explanations. It would receive evidence identifiers, allowed recommendations, and uncertainty labels. It would not calculate measurements, select unsupported treatments, or override insufficient evidence. Local templates would cover the entire core experience. A future cloud option would require opt-in and send only necessary structured data, not raw audio by default.

## Adaptive measurement algorithm

The proposed MVP policy would maintain observations, quality flags, sampled locations, and unresolved questions. It would generate candidates: repeat a questionable sample, sample an uncovered listening area, or compare two locations relevant to a suspected pattern.

For each feasible candidate, a normalized heuristic score would balance:

**priority = quality-repair value + coverage value + hypothesis-separation value − user effort**

Weights and quality gates would be tunable and versioned, with no claim that this score is a mathematically validated information-gain estimate. Hypothesis-separation value would reward comparisons expected to distinguish plausible explanations, such as persistent room-wide noise versus a local pattern. Poor positioning or incompatible capture settings would first trigger repair rather than encourage more unreliable samples.

The highest-priority safe, accessible candidate would become a prompt with its reason. After each observation, the policy would update the map, revise evidence, and rescore. A skipped location would be removed from candidates. It would stop when no useful candidate remains under configured criteria, the session budget is reached, or the user stops. Unresolved questions would remain visible; stopping would not imply a complete diagnosis.

## Spatial diagnosis and recommendations

The MVP would store points on a manually scaled 2D plan with approximate position uncertainty. Optional AR anchors would assist placement, with relocalization checks and manual correction. Sparse point data cannot identify a source direction or resolve the full room sound field. Interpolation would be stretch work and explicitly estimated.

A deterministic evidence engine would combine spatial contrasts, repeatability, classifier suggestions, and user context. It would distinguish “higher recorded energy here” from “possible nearby noise contribution.” A curated recommendation table would attach a reversible action, rationale, assumptions, and reassessment step to each supported finding. It would abstain when evidence is insufficient.

What-if simulations would be separate from observations. For example, a later simplified absorption scenario would require declared room-volume and material assumptions and would show sensitivity to those assumptions, not a guaranteed treatment outcome.

## Storage and offline-first operation

Room profiles would use a local Room database: geometry and coordinate system; observation features and units; timestamps and conditions; device/route and calibration metadata; quality flags; model/policy versions; and findings linked to evidence. Any retained audio would require explicit user choice and app-private storage, with deletion controls. Camera frames would not be retained by default.

Bundled models, rules, and explanation templates would enable capture, analysis, guidance, diagnosis, and local review without a cloud API. Optional exports would retain evidence labels and provenance. Power, thermal load, latency, and battery use would need profiling on the intended demonstration device; no iQOO-specific hardware capability or performance is assumed.

[Repository overview](../README.md) · [Product concept](concept.md) · [Feasibility](feasibility.md)
