# BikeGesture HCI

Hands-free Android application for cyclists that maps real-time oral facial gestures to media volume and playback controls, developed as part of a Human-Computer Interaction (HCI) course project at **Université Grenoble Alpes (UGA)**.

## Overview

Adjusting media volume or skipping tracks while riding a bicycle can distract from steering and road awareness. **BikeGesture HCI** provides an eyes-free, hands-free alternative using live front-camera blendshape tracking (`MediaPipe FaceLandmarker`) filtered through hysteresis thresholds, dwell timers, and cadence controls before dispatching commands to Android's `AudioManager` and media key pipeline.

Scope is intentionally focused on **volume and media playback** (excluding map zoom/pan navigation).

## Architecture

```text
Front Camera (CameraX Live Stream)
        │
        ▼
MediaPipe FaceLandmarker (52 blendshape scores)
        │
        ▼
OralGestureController (thresholds, hysteresis, dwell, cadence, cooldown, ToneGenerator)
        │
        ├──▶ Android / Media (AudioManager, media keys, system beeps)
        └──▶ MainActivity / UI (camera preview & state feedback)