# Engineering Challenges

Outcomes describe intended behaviour of the design; no metrics are claimed.

---

## 1. Honest about what is real

**Problem**
An app like this can easily mislead.

**Engineering approach**
The only real sensor value is labelled as a magnetic reading, and the rest is presented as entertainment.

**Trade-offs**
Less mystique in the copy.

**Outcome**
Users know it is a game.

---

## 2. Recording a clip with the ghost in it

**Problem**
An effect drawn over the camera preview is not part of the recorded video.

**Engineering approach**
A Kotlin exporter composes the overlay into the video.

**Trade-offs**
Native code to maintain for one feature.

**Outcome**
Shared clips look like what was on screen.

---

## 3. Content with rules

**Problem**
Horror writing can drift into unsuitable territory.

**Engineering approach**
Bundled stories follow written content guidelines and work offline.

**Trade-offs**
Content changes need review.

**Outcome**
The library is consistent and available without a network.
