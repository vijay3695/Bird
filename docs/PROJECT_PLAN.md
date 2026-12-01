# Product and Development Plan

## Product vision
Bird Branch Puzzle is a relaxing portrait mobile sorting puzzle. Players move the top bird between branches. Four matching birds on one branch are cleared together and fly away; the branch becomes reusable after the visual flight sequence.

## Locked decisions
- Flutter and Dart; Android first, iOS-ready.
- Custom Flutter Canvas renderer; no Unity, Godot, Three.js, Flame or other game engine.
- Side-view composition with layered 2.5D bird artwork.
- Portrait orientation.
- Independent bird animation and a central scene clock.
- Four matching birds fly away together.
- Distinct environment for each chapter.
- Procedural levels with replayable solution proof.
- Offline gameplay and local saves; no required backend, account or network.
- OpenCode is the implementation agent; GitHub Actions is the remote build/test environment.

## Core gameplay
- Four birds per colour.
- Four slots per branch.
- Move only the top bird.
- Destination must be empty or have a matching top bird.
- Full branches cannot receive birds.
- Four matching birds on a branch clear automatically.
- Cleared branches are reusable after the visual group-flight sequence.
- The level is complete when the board is empty.

## First playable prototype
- Three bird colours: blue, red and brown.
- Five branches.
- One environment.
- One complete layered bird rig, reused with supported colour variations.
- Tap-to-move.
- Idle, blink, head look, wing movement, takeoff and landing.
- Four-bird synchronized group flight.
- Twenty generated levels with replay-verified solutions.
- Undo, restart and local progress save.
- Offline operation.

## Development phases
1. **Foundation:** Flutter project, Android/iOS folders, portrait configuration, pinned SDK, docs, linting and CI; verify Android debug APK.
2. **Puzzle engine:** immutable board state, movement rules, auto-clear, win condition, history, undo and restart.
3. **Generator:** deterministic reverse construction, inverse scrambling, solution recording, replay validation and fingerprints.
4. **Independent solver:** BFS for small states and memory-conscious search for larger audit fixtures. Timeout means UNKNOWN.
5. **First bird rig:** original layered bird, pivots, manifest, asset loader and preview tooling.
6. **Animation:** shared frame clock, idle scheduler, blink, look, chirp, wing check, stretch and hop.
7. **Movement:** preparation, takeoff, curved flight, landing and branch response.
8. **Group flight:** coordinated four-bird launch, individual trajectories, particles, exactly-once guard and safe branch reuse.
9. **Environment/audio:** first chapter, local ambience and sound effects.
10. **Playable prototype:** UI, engine, renderer, save system and physical-device verification.
11. **Production preparation:** more species/chapters, difficulty tuning, stress tests, low-end profiling and release preparation.

## What is needed

### Software
- Flutter SDK with an exact stable version pinned.
- Dart bundled with Flutter.
- Git.
- Android SDK/platform tools for local builds, or GitHub Actions for remote builds.
- Android test device(s).
- OpenCode configured for this repository.
- GitHub Actions enabled.
- macOS/Xcode access later for iOS compilation and signing.

### Artwork
- Original bird concept sheets.
- Transparent PNG layers with consistent canvas and pivots.
- Versioned JSON manifests.
- Branch artwork and landing anchors.
- Chapter backgrounds and decorations.
- UI icons/buttons.
- Optional particle sprites.

### Audio
- Bird chirp variations.
- Group chirp.
- Wing flap, takeoff and landing.
- Branch creak.
- Level completion and UI sounds.
- Chapter ambience.

### Decisions still required
- Exact Flutter SDK version.
- Android application/package ID.
- Minimum and target Android SDK, chosen against current toolchain requirements.
- Repository source license.
- Asset sourcing/license policy.
- Final palette and bird concepts.
- Whether hints are part of the first prototype.
- Android release signing and iOS signing arrangements.

Do not guess these values. Record decisions in DECISIONS.md before implementation depends on them.

## Quality gates
- Puzzle rules never depend on animation timing.
- Invalid moves cannot mutate board state.
- Every accepted generated level has a solution replayed through production rules.
- Solver timeout is never reported as unsolvable.
- Group flight runs exactly once.
- A branch cannot be reused during an unsafe visual sequence.
- Progress survives interruption.
- No network is required.
- CI passes before a change is accepted.
- APK availability is verified from a successful workflow artifact.

## Scope control
Do not build hundreds of assets before the first rig works. Keep ads, monetization, online accounts, leaderboards, analytics and remote level services out of the first prototype.
