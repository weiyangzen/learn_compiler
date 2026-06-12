# Research: sources/rust/compiler/rustc_mir_dataflow/src/framework/direction.rs

## Purpose

`direction.rs` defines direction-specific execution of transfer effects for the dataflow framework. It abstracts the differences between forward and backward analyses for fixpoint iteration, cursor replay, and result visiting.

## Important APIs and Data Structures

- `Direction` trait declares `IS_FORWARD`, `apply_effects_in_block`, `apply_effects_in_range`, and `visit_results_in_block`.
- `Forward` walks statements then terminator and propagates to successors.
- `Backward` walks terminator then statements in reverse and propagates to predecessors.
- The code handles `CallReturnPlaces`, `TerminatorEdges`, `SwitchTargetIndex`, and early/primary `EffectIndex` ranges.

## Control Flow

Forward block application applies all statement effects, applies the terminator effect, then propagates through terminator edges. It treats successful call/inline-asm/yield returns separately, and clones state for per-edge `SwitchInt` effects. Backward block application applies effects in reverse within the current block, then propagates to predecessor blocks, applying call-return effects when the predecessor reaches this block through a successful return/resume edge.

Range application is used by cursors and carefully applies only the effects between two ordered `EffectIndex` values. Visitor application mirrors direction order and invokes `ResultsVisitor` callbacks after each early or primary effect.

## Dependencies

The file depends on MIR block and terminator types, `Analysis`, `ResultsVisitor`, `EffectIndex`, `Effect`, and `SwitchTargetIndex`.

## Integration Points

Every `Analysis` selects a `Direction`, defaulting to `Forward`. The solver in `framework/mod.rs`, cursor replay, Graphviz diff collection, and visitor traversal all route through this trait.

## Risks

Edge-specific behavior is subtle: successful call destinations, unwinds, inline asm, yields, and `SwitchInt` per-edge effects must not leak to the wrong path. Backward `SwitchInt` edge effects are explicitly unsupported and bug if requested. Range replay has boundary-sensitive terminator indexing.

## Test and Build Signals

`framework/tests.rs` exercises forward and backward cursor replay. Broader signals include borrow-checker and MIR optimization tests involving calls with unwinds, yields, inline asm outputs, and enum `SwitchInt` edges.
