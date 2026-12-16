# Technical Case Study: Ghost Detector

A horror entertainment app with simulated ghost hunts, a spirit box, camera effects and spooky stories. For fun only. It is based on read-only inspection of the project. No source is reproduced; descriptions are deliberately high level.

## 1. Context

Ghost Detector is a spooky toy for parties and late nights. Everything supernatural in it is staged by the app.

## 2. Requirements that shaped the design

| Area | Requirement |
|---|---|
| Honesty | Always described as simulated entertainment |
| Offline | Stories work without a network |
| Content | Writing follows guidelines |
| Reach | 14 interface languages |


## 3. Architecture

The main parts, from the interface down: Views; View models; Services; Bundled content. See [ARCHITECTURE.md](ARCHITECTURE.md) for diagrams.

## 4. Key decisions

### Honest about what is real

An app like this can easily mislead. So the only real sensor value is labelled as a magnetic reading, and the rest is presented as entertainment. Less mystique in the copy.

### Recording a clip with the ghost in it

An effect drawn over the camera preview is not part of the recorded video. So a Kotlin exporter composes the overlay into the video. Native code to maintain for one feature.

### Content with rules

Horror writing can drift into unsuitable territory. So bundled stories follow written content guidelines and work offline. Content changes need review.

## 5. Technology

| Layer | Technology |
|---|---|
| App | Flutter / Dart, `provider` |
| Device | `camera`, `sensors_plus`, `record` |
| Media | `just_audio`, `video_player`, `async_wallpaper` |
| Native | Kotlin video exporter |
| Services | Firebase, purchases, ads |
