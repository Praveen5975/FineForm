# Architecture (concept level)

Design principle: **the phone is the system.** All capture, inference, storage and reporting happen on-device.

## Pipeline

| Stage | Purpose | Notes |
|-------|---------|-------|
| 1. Guided capture | Position the user and phone | Voice cues, on-screen framing guide, motion-sensor steadiness/level check |
| 2. Quality & view check | Decide if the recording can support the intended metrics | Full body visible, lighting, distance, view angle, pose confidence. Failure gives "can't assess reliably" |
| 3. Pose estimation | Body landmarks per frame | On-device model, hardware-accelerated where available |
| 4. Phase segmentation | Split reps into phases | Squat: descent / bottom / ascent. Jump: take-off / flight / landing / stabilisation |
| 5. Task metrics | Joint-angle and alignment estimates | Only metrics valid for the recorded view |
| 6. Pattern linking | Connect comparable findings across tasks | Requires comparable metrics, otherwise no link is made |
| 7. Personal baseline | Compare with the user's prior sessions | Accounts for measurement uncertainty and recording conditions |
| 8. Movement profile | One structured summary | Task findings, recurring patterns, strengths, changes |
| 9. Corrective plan | Reviewed exercise suggestions | Library marked "pending physio review" until reviewed |
| 10. Reassessment | Repeat and compare | Closes the loop back into the baseline |

## Data and privacy
- Video processed and stored locally. No cloud upload in v1.
- Stored: derived landmarks/metrics, session metadata, reports. Raw video optional and user-controlled.
- Export is user-initiated only.

## Confidence handling
Every metric carries: validity for the recorded view, pose confidence, and rep-to-rep consistency. Below threshold, the metric is hidden and the report says why.

## Candidate technology (not decided)
Android app; an on-device pose model (e.g. a mobile-optimised open pose model); local database. Final choices will follow device selection and feasibility testing. This document makes no performance claims.
