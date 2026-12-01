# Bird Branch Puzzle

An offline-first portrait mobile sorting puzzle built with Flutter and Dart, using a custom 2.5D Canvas renderer. No Unity, Godot, Three.js, Flame, or other game engine.

## Project status

**Planning and architecture baseline.** The repository is being prepared before implementation. No production game code, artwork, audio, APK, or verified gameplay exists yet.

## Locked direction

- Android first; architecture remains compatible with a future iOS release.
- Flutter UI and custom Canvas rendering.
- Side-view composition with layered 2.5D bird artwork.
- Birds have independently animated body parts, eyes, beaks, wings, tails, and feet.
- Four matching birds on one branch fly away together.
- The cleared branch becomes reusable after its visual flight sequence.
- Unlimited practical procedural levels, each accepted only after a constructive solution is replayed successfully.
- Offline gameplay and local saves; no required account, server, or network connection.
- Portrait orientation.

## Read the project plan

- [Product and development plan](docs/PROJECT_PLAN.md)
- [Technical architecture](docs/ARCHITECTURE.md)
- [Puzzle rules and state model](docs/PUZZLE_RULES.md)
- [Level generation and solvability](docs/LEVEL_GENERATION.md)
- [Bird artwork and asset requirements](docs/ART_ASSET_SPEC.md)
- [Animation pipeline](docs/ANIMATION_SPEC.md)
- [Testing and acceptance criteria](docs/TESTING.md)
- [Development setup and OpenCode instructions](docs/DEVELOPMENT.md)
- [Asset and external-resource checklist](docs/ASSET_CHECKLIST.md)
- [Decision log](docs/DECISIONS.md)

## Development principles

1. Build a small, correct puzzle engine before producing large amounts of artwork.
2. Keep puzzle rules independent of Flutter widgets, rendering, and animation timing.
3. Never publish a generated level until its recorded solution has passed replay validation.
4. Keep the first prototype small and testable.
5. Verify builds and tests; never report an artifact that was not actually produced.
6. Track asset provenance and license compatibility before distribution.

## Initial prototype

The first playable prototype targets three bird colours, five branches, one environment, 20 generated and verified levels, tap-to-move, automatic four-bird clearing, group flight, undo, restart, and local progress saving.

## Current status

See [docs/PROJECT_PLAN.md](docs/PROJECT_PLAN.md) for phases, dependencies, deliverables, and what is still needed.