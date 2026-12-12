# EchoMap — Adaptive Acoustic Intelligence

**Find a better place to record—with the room and budget you have.**

> **Status: Concept / Proposed · iQOO mobile hackathon · Round 1 idea submission**  
> This repository describes a proposed Android product. No application, trained model, acoustic results, or validated improvement is included.

EchoMap is an **AI-powered recording-space optimization assistant for content creators**. It would compare candidate recording setups, guide the next useful measurement, and explain practical changes within the creator's equipment and budget constraints.

## The creator problem

A creator can invest in a microphone, camera, and lighting yet still struggle with background noise, reflections, or inconsistent sound in a bedroom or home studio. Acoustic expertise and professional treatment may be inaccessible or expensive for the intended audience. EchoMap would help creators investigate their existing setup before spending more.

Although creators remain EchoMap's primary audience, its acoustic comparison capabilities could also support educational environments by helping educators assess differences between classroom listening positions and explore practical ways to improve speech clarity.

Primary users are **YouTubers, podcasters, Instagram and short-form video creators, voiceover artists, independent musicians, and home recording enthusiasts**. The Indian creator ecosystem is an important intended market. Local processing, user-entered budgets in INR, and no-purchase suggestions would support an accessible starting point. These are product choices, not claims about market size, adoption, or proven demand.

## The proposed experience

**Choose a recording goal → scan and confirm the space → survey candidates → adapt measurements → compare positions → get setup coaching → review and remeasure.**

![Proposed creator workflow with an adaptive measurement loop](assets/concept-diagram.png)

| Proposed capability | What the creator would receive |
| --- | --- |
| Purpose-aware setup | Talking-head video, voiceover, podcast, singing, or instrument recording, plus equipment and budget constraints |
| Simplified room representation | Camera-assisted, user-confirmed layout and a few feasible candidate setups; manual fallback |
| Acoustic survey | Ambient spectra, digital levels, variation, and capture-quality indicators at candidate points |
| Adaptive measurement | A reasoned prompt to repeat a poor sample or compare a setup that could resolve uncertainty |
| **Recording Position Optimizer** | A comparison of tested positions, with reasons, alternatives, missing evidence, and confidence |
| **AI Setup Coach** | Evidence-linked actions and separately labeled general placement guidance within budget |
| Results and remeasurement | Recommended tested candidate when justified, alternatives, microphone suggestions, and matched before/after observations |

All capabilities are proposed. The future MVP would focus on passive audio, simple mapping, on-device sound classification, transparent comparison rules, and a confidence-aware dashboard. AR overlays and controlled speaker sweeps would be stretch work.

## Why this workflow is different

**Purpose-aware recording optimization + adaptive measurements + spatial comparison + practical budget-conscious recommendations.**

The proposed innovation is their integration into a decision loop: evidence changes what to measure next and which setup to try. The value is helping a creator make a recording decision rather than only interpreting a sound reading. Room measurement, classification, and placement advice are established ideas; this repository claims neither unprecedented individual features nor proven uniqueness of the combination.

For example, a voiceover creator could compare a desk setup with an interior candidate. If noise varies between captures, EchoMap would request a matched repeat before ranking them. It might suggest checking a fan, then remeasuring. This is illustrative, not a measured result. A lower ambient reading alone would not prove fewer reflections or a better external-microphone recording.

## Why mobile hardware and AI matter

| Resource | Proposed role |
| --- | --- |
| Microphone | Real audio capture, spectra, relative digital levels, and quality checks |
| Camera / CameraX | Help the user mark boundaries, visible surfaces, and recording candidates; no automatic material-property claim |
| IMU / optional ARCore | Motion flags, orientation metadata, and supported tracking; manual positioning fallback |
| Speaker / AudioTrack | Optional controlled excitation for validated exploratory response analysis |
| On-device compute | DSP calculations and suitable LiteRT/TensorFlow Lite sound classification |
| Local storage | Room profiles, equipment, evidence, comparison history, and budgets without a cloud API |

DSP would calculate acoustic features; ML would suggest sound categories. An adaptive policy would select measurements, and an evidence engine would compare setups. An optional LLM could present approved findings in natural language. It would not measure acoustics or calculate unsupported quantities.

## Feasibility and expected impact

A credible prototype would compare a small number of creator setups with real passive capture, camera-assisted manual mapping, adaptive prompts, and curated coaching. It aims to help users try low-cost or no-purchase changes and avoid decisions based on unexplained scores. No user benefit or audio-quality gain has been demonstrated.



Phone response, automatic gain control, ambient changes, and positioning limit accuracy. Uncalibrated levels would use dBFS, not dB SPL or dBA. EchoMap would identify a supported choice among tested candidates, not certify the globally best position. It would not replace professional acoustic equipment.

Educational spaces are a secondary application of EchoMap's acoustic analysis, potentially supporting classroom listening-position comparisons and practical speech-clarity improvements. This would be an extension alongside the creator-focused MVP, not a change in its primary audience. Meeting rooms, home theatres, and theatre-seat intelligence remain future extensions.

## Supporting documentation

- [Product concept, creator journey, and future modes](docs/concept.md)
- [Architecture, measurement boundaries, and platform references](docs/technical-architecture.md)
- [MVP, validation gates, and unresolved risks](docs/feasibility.md)

Evidence labels throughout: **Measured** = recording-derived quantity; **Estimated** = inference or approximation; **Simulated** = hypothetical outcome under stated assumptions. Platform references establish API capabilities, not EchoMap accuracy.
