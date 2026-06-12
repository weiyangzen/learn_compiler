# Research: sources/rust/compiler/rustc_mir_dataflow/src/framework/cursor.rs

## Purpose

`cursor.rs` provides random-access inspection of converged dataflow results. Since `Results` stores only block-entry states, `ResultsCursor` recomputes effects inside a block as callers seek to particular MIR locations.

## Important APIs and Data Structures

- `ResultsCursor<'mir, 'tcx, A>` stores the MIR body, borrowed or owned `Results`, current domain state, cursor position, and reset flag.
- `SimpleCow` avoids `ToOwned` requirements for borrowed/owned results.
- Public seek APIs include `seek_to_block_start`, `seek_to_block_end`, `seek_before_primary_effect`, `seek_after_primary_effect`, and `apply_custom_effect`.
- `CursorPosition` records a block and optional `EffectIndex`.

## Control Flow

The cursor starts at bottom with `state_needs_reset = true`. On seek, it resets to the target block entry if the block changes, a custom effect was applied, or the current position is past the target in the analysis direction. Otherwise it advances by calling `A::Direction::apply_effects_in_range` over the remaining `EffectIndex` interval. Direction decides whether block entry means block start or block end.

## Dependencies

It depends on `Analysis`, `Direction`, `Effect`, `EffectIndex`, `Results`, MIR `Body`, `BasicBlock`, `Location`, and debug-only reachable-block bitsets.

## Integration Points

Consumers use cursors after `Analysis::iterate_to_fixpoint().into_results_cursor(body)`. `rustc_peek`, `MaybeRequiresStorage`, and Graphviz formatting use cursor seeks to inspect point states or apply edge-specific call-return effects.

## Risks

Incorrect ordering between early and primary effects yields off-by-one dataflow observations. Seeking backward within a block can become quadratic because the cursor must reset and replay. Debug assertions reject unreachable blocks unless tests explicitly call `allow_unreachable`.

## Test and Build Signals

`framework/tests.rs` constructs synthetic forward and backward analyses and seeks between every possible target to verify cursor state. MIR dataflow consumers also indirectly test cursor correctness through `rustc_peek` and graphviz dumps.
