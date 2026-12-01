# Animation Pipeline

## Principles
- Layered 2.5D art and fixed side view.
- One scene-level animation clock.
- Each bird instance owns independent pose and behaviour state.
- Puzzle logic is authoritative and independent.
- Clips are deterministic for normalized progress.
- Pause/resume and reduced motion are required.

## Bird rig
Each rig has independently transformed layers. A layer has an immutable image reference, pivot, z-index and per-instance translation, rotation, scale and opacity. Shared image assets are reused; pose state is per bird.

## Clock and scheduler
Use one ticker/frame scheduler at scene level. It provides elapsed time, delta seconds, paused and reduced-motion state. A shared scheduler updates birds. Do not allocate one repeating AnimationController per bird. Clamp large deltas after lifecycle interruptions.

## Idle state machine
States: IDLE, BLINK, LOOK_AROUND, CHIRP, WING_CHECK, STRETCH, HOP, SELECTED, PREPARING_TO_MOVE, TAKEOFF, FLYING, LANDING, CELEBRATION and GROUP_FLIGHT.

Initial random timing targets:
- Blink: 2–6 seconds.
- Look around: 4–10 seconds.
- Chirp: 8–20 seconds.
- Wing check: 12–25 seconds.
- Stretch: 15–30 seconds.
- Hop: 15–35 seconds.

These are tuning targets, not gameplay rules. Use a cosmetic random stream separate from level generation. Idle actions cannot interrupt movement, landing or celebration. Every clip restores a neutral pose when completed or cancelled.

## Bird movement
1. Look toward destination.
2. Body crouches/prepares.
3. Wings open.
4. Takeoff.
5. Curved flight using cubic Bézier interpolation.
6. Subtle body orientation adjustment.
7. Landing.
8. Wings fold.
9. Body settles.
10. Idle scheduler resumes.

Use elapsed time, not frame counts. Tune durations on device.

## Four-bird group flight
1. Receive one GroupCleared domain event with stable event/session ID.
2. Lock affected visual interaction.
3. Four birds acknowledge each other.
4. Coordinated chirp.
5. Wings spread.
6. Branch bends.
7. Four birds launch in one synchronized takeoff event.
8. Each follows a slightly different coordinated curved path.
9. Feather/sparkle particles play.
10. Visual objects are retired.
11. Branch visual lock is released.

Logical state is already cleared before animation begins. Keep visual bird objects in a transient animation collection. Use an idempotency guard keyed by clear event ID. Branch becomes interactive only after safe completion.

## Branch animation
States: IDLE, OCCUPIED, BENDING, RELEASING, RETURNING, EMPTY. Landing produces subtle bend/recoil. Group takeoff produces release. Return with damped interpolation. This is visual, not physics simulation.

## Flight paths and particles
Use cubic Bézier paths calculated from current and destination anchors. Keep normal moves within the scene; group-clear paths may leave the scene. Use a bounded particle pool with finite lifetimes and reduced-motion alternatives.

## Lifecycle
When backgrounded, pause clock/scheduler, suspend sounds, preserve puzzle state and invalidate stale callbacks. On resume reconstruct a consistent pose. Undo/restart cancels the visual sequence and rebuilds from authoritative state.

## Tests
Test clip endpoints, neutral-pose restoration, staggered idle timing, no idle/movement conflict, path continuity, exactly-once group takeoff, branch locking, lifecycle suspension, reduced motion and stale callback rejection.
