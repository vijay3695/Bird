# Testing and Acceptance Criteria

## Strategy
1. Pure Dart unit tests for puzzle and generator.
2. Deterministic tests for animation state machines and geometry.
3. Widget tests for menus and interaction surfaces.
4. Integration tests for full gameplay.
5. Physical-device performance and interruption tests.

A successful compile alone does not mean the game works.

## Puzzle tests
Cover empty source, invalid indices, same source/destination, full destination, matching/mismatching destination, top-only movement, four-bird clearing, non-matching no-clear, branch reuse, win, undo after normal move, undo after clear, restart and invalid-move immutability.

Assert board invariants after every transition.

## Generator tests
Cover deterministic same-seed output, variety across seeds, correct per-colour counts, branch capacity, no completed starting branch, legal solution moves, expected/no unexpected clears, empty final board, count invariants, stable fingerprints, duplicate rejection and bounded generation attempts.

Every accepted level must pass the production solution replayer.

## Solver tests
Use known small solvable and unsolvable fixtures. Verify replayable BFS solutions, exhaustive proof for small unsolvable fixtures, search budget, UNKNOWN on timeout, valid branch mapping after canonicalization and no input-state mutation.

## Animation tests
Cover blink/wing neutral restoration, staggered idle, no idle interruption of movement, flight path endpoints, landing, exactly-once group event, four synchronized takeoffs, branch lock, undo/restart cancellation, background pause/resume and reduced motion.

## Rendering/assets tests
Cover manifest parsing, missing asset diagnostics, dimensions, layer order, pivots, viewport scaling, safe areas, cache reuse and chapter asset release. Add golden tests only for stable fixtures.

## Integration flow
1. Launch app.
2. Load known test level.
3. Select source.
4. Move bird.
5. Trigger four-bird clear.
6. Verify logical board is cleared.
7. Verify group-flight presentation.
8. Reuse branch after safe completion.
9. Complete level.
10. Save progress.
11. Restart app.
12. Restore progress.

## Stress tests
Early target: 1,000 generation attempts. Mature suite target: 10,000. Report attempts, accepted/rejected candidates, validation failures, duplicate rejections, average/worst generation time, solution length distribution and solver audit statuses.

Zero invalid levels may be accepted. Candidate rejection is expected; unexplained validation failures are not.

## Performance
Measure average/worst frame time, memory, startup, asset loading, long-session growth, battery/thermal behaviour and animation smoothness on low-end, mid-range and modern Android devices.

Initial goals, not achieved claims: target 60 FPS on capable devices, reduced-effects mode for constrained devices, aim below 300 MB gameplay memory and below 3 seconds startup.

## Release gate
Require static analysis, automated tests, generator stress tests, Android build, physical-device installation, end-to-end gameplay, save recovery, asset license/provenance review and no known critical gameplay defect.
