# Level Generation, Solvability and Difficulty

## Guarantee strategy
Construct boards by reversing valid forward operations from the completed state. Record inverse operations and reverse that record to obtain a known forward solution. Replay every solution through production MovementRules before accepting a level.

An independent solver is a secondary audit and difficulty estimator. A solver timeout means UNKNOWN, not UNSOLVABLE.

## Parameters
For C colours: total birds = 4*C; branch capacity = 4. Prototype: three colours and five branches. Increase parameters only after verifying the construction and playtesting.

## Deterministic seeds
Derive a stable 32-bit seed from level number, generator version and explicit difficulty parameters. Use a documented stable hash such as FNV-1a, not a runtime hash that may change. Same inputs/version must reproduce the same board.

Use separate random streams for puzzle generation and cosmetic bird behaviour.

## Inverse operations

### Inverse-clear
A forward clear moves a source top bird onto three matching birds and clears all four. Reverse it by restoring three matching birds to the destination and the triggering bird to the source. Check capacities/invariants and record the operation. Forward replay must clear exactly the intended group.

### Inverse ordinary move
Reverse a non-clearing forward move by removing the top bird from the current destination and appending it to the original source. Check reconstructed source capacity, forward destination legality and ensure the forward move would not trigger an unintended clear. Record only if all preconditions hold.

## Reverse-clear chain
A simple construction uses C colours and C+2 branches:
1. Start from an empty completed board.
2. Restore three colour-0 birds to destination B0 and the triggering colour-0 bird to spare branch E.
3. For colour 1, use B0 as the source for its triggering bird and restore three colour-1 birds to B1.
4. Continue with the previous destination as source and a new destination for each colour.
5. Reverse the recorded clear operations to obtain the forward clearing sequence.

Three-colour illustration:
- E = [red]
- B0 = [red, red, red, blue]
- B1 = [blue, blue, blue, green]
- B2 = [green, green, green]
- one additional empty branch

Forward: move green from B1 to B2 and clear; move blue from B0 to B1 and clear; move red from E to B0 and clear.

This is an explanatory construction. Code must encode exact indices and validate operation ordering.

## Additional scrambling
Apply randomized inverse ordinary moves to make the board less obvious while preserving a known path. Validate every candidate inverse move on a copy, enforce bounded attempts and reject starting boards with completed monochrome branches.

The full forward solution undoes the added inverse ordinary moves first, then executes the reverse-clear chain.

## Replay validator
Check every solution move with production MovementRules. Verify legal moves, expected clears, no unexpected clears, correct bird counts, valid branch indices and an empty final board. Reject failures with diagnostics.

## Independent solver
Use BFS for small states and IDA* or another documented memory-conscious search for larger audits. Include canonical encoding, duplicate detection, search budgets, cancellation and metrics. If branch permutation symmetry is used, retain a mapping back to real branch indices.

Return SOLVED, UNSOLVABLE only when exhaustively established, or UNKNOWN. Constructive replay is the primary proof for generated levels.

## Variety and difficulty
Fingerprint canonical board states and reject recently repeated boards using bounded history. Do not claim infinite unique boards; the state space is finite.

Track solution length, mixed branches, empty branches, legal alternatives, blocked moves, solver effort and recent similarity. Calibrate with playtesting.

Initial progression proposal (not a proven balance curve):

| Level | Colours | Branches |
|---|---:|---:|
| 1–5 | 3 | 5 |
| 6–15 | 3–4 | 5–6 |
| 16–30 | 4–5 | 6–7 |
| 31–60 | 5–6 | 7–8 |
| 61–100 | 6–7 | 8–9 |
| 101–200 | 7–8 | 9–10 |
| 201+ | 8 | 10 |

## Stress testing
Early target: 1,000 attempts. Mature suite target: 10,000 attempts. Report attempts, accepted/rejected candidates, validation failures, duplicate rejections, generation time, solution length distribution and solver audit outcomes. Zero invalid levels may be accepted. Rejections should be observable in development diagnostics.
