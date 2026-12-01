# Technical Architecture

## Summary
Flutter widgets provide menus and app UI. A custom CustomPainter/Canvas scene draws gameplay. There is no game engine.

## System boundaries
- **Application:** navigation, theme, home, gameplay shell, settings and safe areas.
- **Game:** active session, input routing, viewport conversion and event dispatch.
- **Puzzle:** pure Dart board state, legal moves, auto-clear, win, history, generator, validator and solver.
- **Animation:** bird poses, clips, idle scheduling, flight paths, group flight and branch response.
- **Rendering:** reads visual snapshots and draws backgrounds, branches, birds, shadows, particles and selection.
- **Persistence:** versioned local saves, progress, settings and recovery.

The puzzle layer must not import Flutter widgets, Canvas, image assets or animation classes. Animation cannot decide move legality or victory. Rendering cannot mutate authoritative game state.

## Runtime flow
1. Gesture reaches the gameplay surface.
2. Viewport converts screen coordinates to logical coordinates.
3. Input controller resolves source/destination branches.
4. Game controller asks MovementRules to validate/apply.
5. Puzzle engine returns a new state and domain events.
6. Game session commits state and records undo history.
7. Animation system receives events and creates transient visual objects.
8. Renderer draws the visual snapshot.
9. Save layer persists at safe transaction boundaries.

Logical clearing happens before its visual flight. Animation completion is never the source of truth.

## Suggested layout
~~~text
lib/
  app/ core/ game/
  puzzle/
    models/ rules/ history/ generation/ solver/ validation/
  birds/ branches/ animation/ rendering/
  environments/ audio/ progression/ storage/ ui/
assets/
  birds/ branches/ environments/ effects/ ui/ audio/ manifests/
test/ integration_test/ docs/ .github/workflows/
~~~

Only create files with a real implementation purpose; avoid empty placeholders.

## Viewport and camera
Use a logical portrait coordinate system, initially designed around a 720 x 1440 reference canvas. This is not a physical screen resolution. Convert between screen and game coordinates and account for aspect ratio, safe areas and device pixel ratio.

Use a fixed side view. There is no 3D camera; depth comes from layered artwork, overlap, shadows and scenery.

## Render order
1. Background.
2. Distant decorations.
3. Background branches.
4. Main branches.
5. Bird shadows.
6. Birds.
7. Foreground foliage.
8. Flight particles.
9. Selection feedback.

Isolate static Flutter UI from the high-frequency painter where practical. Avoid rebuilding the entire widget tree each frame.

## Frame clock and lifecycle
Use one scene-level frame clock driven by Flutter ticker/frame scheduling. It exposes elapsed time, delta time, paused and reduced-motion states. A shared scheduler updates bird instances; do not create a repeating AnimationController per bird.

On backgrounding, pause the clock and idle scheduler, suspend audio, preserve logical state and prevent stale callbacks. On resume, reconstruct a consistent visual pose and clamp unusually large deltas.

## Bird rig and rendering
Each bird instance owns independent pose state. Shared asset definitions and decoded images are immutable and reused. A rig layer has image, pivot, z-order, translation, rotation, scale and opacity. Load assets before gameplay; never decode images or parse manifests inside the render loop.

## Input
Initial interaction is tap-to-move. Tapping a branch selects its top bird; tapping a destination requests a move; tapping the selected branch deselects. Input sends commands to GameController and never edits branch arrays. Drag-and-drop can be added later without changing puzzle rules.

## State ownership
- PuzzleState: authoritative logical board.
- GameSession: level identity, history and session status.
- BirdInstance/BirdRig: visual pose and animation.
- BranchInstance: visual bend/sway.
- ProgressData: completed levels, best moves and settings.
- SaveData: versioned persistence.

## Performance
Measure before optimizing. Reuse decoded images, cache manifests, pool particles where justified, avoid hot-loop allocations, skip invisible objects and release chapter assets when no longer needed.

Initial goals to measure, not achieved claims: target 60 FPS on capable devices, reduced-effects fallback, gameplay memory aim below 300 MB and cold startup aim below 3 seconds.

## Platform
Use shared Dart code. Android is first. Keep platform-specific storage, lifecycle and audio-focus handling behind small adapters. iOS requires macOS/Xcode; an unsigned build is only a compatibility check.
