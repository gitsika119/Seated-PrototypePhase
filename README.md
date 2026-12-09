<picture>
  <source media="(prefers-color-scheme: dark)" srcset="seated-logo-dark.svg">
  <img src="seated-logo-light.svg" alt="Seated" width="220">
</picture>

**An AI form coach for seated strength training.** Prop up a phone, open Seated in the browser, and it learns your own best form, then warns you when it starts to slip, so wheelchair users and older adults can train safely without a trainer.

Nittany AI Challenge 2026–27 · Prototype Phase · Gitika Saini

## How it works
- **AI pose tracking:** MediaPipe Pose Landmarker tracks 33 body points in 3D, on the device.
- **Personal baseline:** the first three reps of each set become the user's own standard; later reps are scored by how far they drift from it.
- **Fatigue warning:** a change-point detector (CUSUM) catches form slipping across a set and says when to stop.
- **Learn mode:** dynamic time warping compares reps to a reference movement to teach new exercises.
- **Private by design:** video never leaves the phone; no account.

## Code
The prototype's source code is kept private during the Prototype Phase. Per the challenge rules, code will be submitted to the Nittany AI Challenge GitHub repository in the MVP Phase, and it is available to reviewers on request.
