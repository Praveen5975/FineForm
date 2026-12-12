# FineForm

**On-device movement screening and injury-prevention support, built around the phone.**

> Record a squat or jump-landing. FineForm shows *where* in the movement something looks off, whether it *recurs* across exercises, how it compares with *your own* earlier sessions, and what to do about it, then re-checks to see if it improved.

![status](https://img.shields.io/badge/status-concept%20%2F%20Round%201-orange) ![platform](https://img.shields.io/badge/platform-Android-green) ![category](https://img.shields.io/badge/category-HealthTech-blue) ![license](https://img.shields.io/badge/license-MIT-lightgrey)

> **Status:** product definition for hackathon Round 1 (idea stage). No production code yet. Nothing here claims validated accuracy. See [Scope & Limits](docs/SCOPE_AND_LIMITS.md).

---

## The problem

Knee and lower-limb injuries during squats, jumps and landings are common among gym-goers, students and amateur athletes. Spotting risky movement habits early normally needs a physiotherapist or a motion-capture lab. Most people have neither.

Existing apps mostly score **one exercise at a time**. A recurring problem, such as poor knee control, is never connected across exercises, never tied to the person's own history, and rarely turned into a fix that gets re-tested.

## What FineForm does

A phone-camera screening loop:

**Capture → Quality check → Analyse → Phase tagging → Pattern linking → Personal baseline → Profile → Corrective plan → Reassess**

### Five differentiators (one connected experience)

| # | Idea | Example |
|---|------|---------|
| 1 | **Cross-exercise intelligence** | Knee-control deviation appears in squat *and* landing, so it is flagged as a recurring pattern |
| 2 | **Personal baseline** | "Landing control changed vs *your* last session", with a confidence level |
| 3 | **Movement-phase explanations** | "Deviation occurs during landing", not just "form score 62%" |
| 4 | **Combined movement profile** | One profile of strengths, recurring patterns and changes over time |
| 5 | **Closed-loop correction** | Finding → corrective routine → reassessment → did it change? |

We do **not** claim these building blocks are new. Pose estimation, joint angles and exercise feedback exist already (see [Related Work](docs/RELATED_WORK.md)). Our contribution is connecting them into a prevention loop.

## Why the phone is the product

| Phone capability | Role in FineForm |
|---|---|
| **On-device AI** | Pose estimation runs locally: private, offline, low latency. Video never leaves the device |
| **Camera (high frame rate where supported)** | Landings are fast; more frames give better phase detection |
| **Motion sensors** | Check the phone is steady and level before analysis |
| **Voice** | Hands-free setup cues and rep feedback while the user is moving |
| **Display** | Smooth skeleton-overlay replay with the problem phase highlighted |
| **Haptics** | Confirms a valid recording and rep count |

Target device family: **iQOO smartphones**. Device-specific optimisation will be based on verified specifications of the chosen model, not assumed.

## Honest by design

If the camera view or video quality cannot support a measurement, FineForm says **"Can't assess reliably"** instead of showing a number. Findings are shown only when pose confidence is adequate *and* the observation repeats across reps.

FineForm is a **screening and prevention-support aid**. It does not diagnose, predict injuries, or replace a physiotherapist.

## Architecture (concept)

```mermaid
flowchart LR
  A[Guided capture] --> B[Quality & view check]
  B -->|unsuitable| X[Can't assess reliably]
  B -->|ok| C[On-device pose estimation]
  C --> D[Phase segmentation]
  D --> E[Task-specific metrics]
  E --> F[Cross-exercise pattern linking]
  F --> G[Personal baseline compare]
  G --> H[Combined movement profile]
  H --> I[Corrective plan]
  I --> J[Reassessment]
  J --> G
  subgraph Phone[On the phone only]
    A; B; C; D; E; F; G; H; I; J
  end
```

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

## Scope

- **v1:** squat + jump-landing, five differentiators at a basic level
- **v2:** running, lunge, more phases
- **v3:** physiotherapist view, validation study against reference motion capture

Full roadmap: [docs/ROADMAP.md](docs/ROADMAP.md)

## Documentation

- [Product definition](docs/PRODUCT.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Scope & limits](docs/SCOPE_AND_LIMITS.md)
- [Validation plan](docs/VALIDATION_PLAN.md)
- [Related work](docs/RELATED_WORK.md)
- [Roadmap](docs/ROADMAP.md)

## Team

| Name | Role |
|------|------|
| Praveen Balaji G | Team Lead |
| Saranesh S | AI & ML Engineer |
| Nitish M | APP developer |

## License

MIT. See [LICENSE](LICENSE).
