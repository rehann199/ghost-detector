# Architecture

All diagrams are original and conceptual. They describe responsibilities, not production class or file names.

## 1. Layers

```mermaid
flowchart TD
    L0[Views]
    L1[View models]
    L2[Services]
    L3[Bundled content]
    L0 --> L1 --> L2 --> L3
    L3 --> X0[Device]
    L3 --> X1[Media Sources]
    L3 --> X2[Services]
```

## 2. Main flow

```mermaid
flowchart LR
    S[Start scan] --> SIM[Simulated events]
    M[Magnetometer] --> EMF[EMF readout]
    SIM --> UI[Radar, words, camera overlay]
    EMF --> UI
    UI --> CL[Saved photo or clip]
```

## 3. Responsibilities

| Layer | Responsibility |
|---|---|
| Views | Radar, spirit box, camera, stories, wallpapers |
| View models | Scan scripting, audio, gallery |
| Services | Camera, sensor, audio, video export |
| Bundled content | Stories, legends and art |


## 4. Connected systems

| System | Used for |
|---|---|
| Device | Camera and microphone, Magnetometer |
| Media Sources | Wallpaper and ringtone services |
| Services | Firebase, Purchases and ads |
