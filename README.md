# EchoMap — Adaptive Acoustic Intelligence

**Understand a room. Find the next useful measurement. Improve how it sounds.**

> **Status: Concept / Proposed · iQOO mobile hackathon · Round 1 idea submission**  
> This repository describes a proposed Android product. No application, trained model, measurement results, or validated performance is included.

EchoMap would turn a smartphone into a guided acoustic investigation tool: observe indoor sound, associate observations with room locations, identify uncertainty, and recommend the next measurement before suggesting practical improvements.

## The problem

A classroom may be difficult to hear in, a meeting room distracting, or a small studio uneven in sound. Users need to understand **where the issue occurs, what might explain it, and what to try next**. A reading at one location cannot explain the whole room; a colorful map alone cannot establish a cause.

## The proposed solution

EchoMap would combine microphone observations, a simplified room map, deterministic signal processing, and on-device sound classification. Its central feature, **Adaptive Acoustic Intelligence**, would guide an investigation rather than ask users to collect arbitrary readings.

![Proposed EchoMap workflow, including the adaptive feedback loop](assets/concept-diagram.png)

For example, if repeatable noise appears stronger near a classroom window, EchoMap could ask for a comparison at an interior point under the same conditions. It would then update the evidence and suggest checking the window seal or moving a listening position. This is an illustrative workflow, not an observed result or proof of the source.

## Proposed capabilities

| Capability | Value to the user | Scope |
| --- | --- | --- |
| Guided capture and quality checks | Know when to hold still or repeat a sample | MVP |
| Spatial observations | Compare sampled locations on a simple room plan | MVP |
| On-device sound classification | Suggest broad categories such as speech or machinery-like noise | MVP, subject to model validation |
| Adaptive measurement guidance | Choose a repeat or comparison that can resolve uncertainty | MVP, transparent scoring rules |
| Evidence-linked recommendations | See the reason, uncertainty, and a practical next step | MVP |
| AR positioning and controlled excitation | Explore richer positioning and room-response estimates | Stretch |
| What-if scenarios and before/after comparison | Explore assumptions and evaluate an intervention | Stretch |

All capabilities are proposed. The MVP is a future prototype scope, not current functionality.

## What makes it different

**Observe → assess confidence → choose a measurement → update the diagnosis.** EchoMap's proposed distinction is this closed loop: measurement selection and recommendations respond to the evidence already collected. Individual ingredients such as sound meters, classification, and spatial visualization are established techniques; no claim of unprecedented features is made.

## Why a phone—and why AI?

| Phone resource | Proposed role |
| --- | --- |
| Microphone | Capture ambient sound and, where suitable, test responses |
| Speaker | Optional controlled excitation within validated device limits |
| Camera | Help establish a simplified room layout using CameraX; optional ARCore positioning |
| IMU | Detect motion and record orientation; assist AR tracking rather than supply reliable position alone |
| Local compute and storage | Run DSP, compatible LiteRT/TensorFlow Lite inference, and retain room profiles offline |

DSP would calculate spectra, relative levels, and quality indicators. ML would infer sound categories; a deterministic policy would choose the next measurement. Optional generative AI could explain structured findings, but would neither measure acoustics nor invent diagnoses. Core operation would require no cloud API.

## Users, feasibility, and impact

Initial users would include teachers, meeting-room managers, and small studio operators. EchoMap aims to help them prioritize low-cost experiments—such as changing seating, checking a noise source, or trialing absorption—and decide when expert assessment is needed. These are expected benefits, not validated outcomes.

A focused prototype could demonstrate passive sampling, a manual room plan, a small validated classifier, and rule-based adaptive guidance. Kotlin and Jetpack Compose would support the Android experience. Phone microphone response, automatic gain control, ambient noise, and positioning uncertainty constrain conclusions. Uncalibrated levels would use digital units such as dBFS, not claimed sound pressure levels; professional-grade RT60 is outside the MVP.

**EchoMap would be an exploratory aid, not a replacement for professional acoustic measurement equipment or a compliance instrument.**

## Explore the proposal

- [Product concept and user journey](docs/concept.md)
- [Technical architecture, adaptive policy, and platform references](docs/technical-architecture.md)
- [Feasibility, risks, and phased prototype plan](docs/feasibility.md)

Platform links in the architecture document support API feasibility only. They do not validate EchoMap's proposed acoustic accuracy or product benefits.
