# Roadmap and Delivery Gates

## Current stage: planning baseline
The repository currently contains planning documentation only. No Flutter application, gameplay code, artwork, audio, APK or test result exists yet.

## Gate 0 — Ready to implement
- [ ] Choose Flutter SDK version.
- [ ] Choose Android package ID.
- [ ] Decide repository license.
- [ ] Confirm Android SDK targets.
- [ ] Configure OpenCode and GitHub Actions.
- [ ] Create Flutter project.
- [ ] Build first debug APK.

## Gate 1 — Correct puzzle core
- [ ] Immutable puzzle state.
- [ ] Movement rules.
- [ ] Four-bird auto-clear.
- [ ] Win condition.
- [ ] Undo/restart.
- [ ] Unit tests.

## Gate 2 — Proven levels
- [ ] Stable seeded generator.
- [ ] Reverse constructor.
- [ ] Reverse scrambler.
- [ ] Solution recorder.
- [ ] Production-rule replay validation.
- [ ] Independent solver audit.
- [ ] Twenty accepted test levels.

## Gate 3 — Character proof
- [ ] First bird artwork.
- [ ] Layer manifest and pivots.
- [ ] Asset loader/cache.
- [ ] Preview tooling.
- [ ] Idle animation proof.

## Gate 4 — Playable presentation
- [ ] Side-view board renderer.
- [ ] Tap-to-move.
- [ ] Bird flight and landing.
- [ ] Synchronized four-bird flight.
- [ ] Reusable branch.
- [ ] First chapter environment.

## Gate 5 — Prototype complete
- [ ] Twenty verified levels.
- [ ] Undo/restart.
- [ ] Local saves.
- [ ] Basic audio.
- [ ] End-to-end integration test.
- [ ] Physical Android device test.

## Gate 6 — Production preparation
- [ ] 10,000 generation stress attempts.
- [ ] Low-end device profiling.
- [ ] Additional species and chapters.
- [ ] Accessibility/reduced motion.
- [ ] License/provenance review.
- [ ] Release signing/distribution checks.
- [ ] iOS compatibility and later signed build.

A gate is complete only when acceptance evidence is recorded. A placeholder file does not complete a task.
