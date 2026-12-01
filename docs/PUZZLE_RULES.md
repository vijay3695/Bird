# Puzzle Rules and State Model

## Core rules
- Exactly four birds per colour.
- Branch capacity is four.
- Branch arrays are bottom-to-top.
- Only the top bird of a non-empty source may move.
- Destination must be empty or its top bird must match the moving bird.
- A full destination cannot receive a bird.
- After a legal move, four identical birds on the destination clear together.
- Cleared branch is logically empty immediately and visually reusable after its clear sequence is safe.
- Win when no birds remain.
- No starting branch may already contain four matching birds.

## State
Represent each branch as a list of stable colour IDs, bottom-to-top. Use immutable transitions or defensive copies. Nested branch lists must not be mutable by UI code.

~~~dart
class PuzzleState {
  final List<List<int>> branches;
  const PuzzleState({required this.branches});
}
~~~

## Move
~~~dart
class Move {
  final int sourceBranch;
  final int destinationBranch;
  const Move({
    required this.sourceBranch,
    required this.destinationBranch,
  });
}
~~~

## Rule engine contract
~~~dart
abstract interface class MovementRules {
  bool isLegal(PuzzleState state, Move move);
  MoveResult apply(PuzzleState state, Move move);
}
~~~

MoveResult reports status, resulting state, whether a clear occurred, cleared colour and typed domain events. Invalid moves must not change the original state.

## Atomic transition order
1. Validate source/destination indices.
2. Ensure source is non-empty.
3. Read source top bird.
4. Ensure destination capacity.
5. Ensure destination empty or matching top colour.
6. Remove source top.
7. Append bird to destination.
8. Check for four identical birds.
9. Clear all four in resulting logical state if matched.
10. Verify bird-count invariants.
11. Evaluate win condition.

## Invariants
- No branch exceeds four birds.
- Every colour ID is valid.
- No bird is duplicated or lost except four explicitly cleared by the rule.
- Remaining count equals sum of branch lengths.
- For a complete level, remaining count is a multiple of four.
- Each colour has either four remaining birds or zero remaining birds.
- A completed board is empty.

## Undo and restart
A clear-triggering move is one undoable logical action. Start with immutable board snapshots for correctness. Restart restores the exact initial state, not a newly generated board.

During animation, undo/restart must defer or cancel the visual sequence and rebuild visuals from authoritative state. Stale callbacks cannot affect a new session.

## Events
Use typed events such as BirdMoved, GroupCleared, LevelCompleted and MoveRejected. Events are notifications, not a second source of puzzle truth.

## Shared rules
Gameplay, solution replay, validator and solver transition simulation must all use the same MovementRules implementation.
