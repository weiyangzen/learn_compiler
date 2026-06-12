# Research: sources/rust/compiler/rustc_type_ir/src/search_graph/stack.rs

## Purpose

This file defines the search graph's evaluation stack and stack entries. It provides indexed stack storage, duplicate-entry checks, and helpers for finding cycle heads and iterating path kinds through the active solver stack.

## Important APIs/data structures

- `StackDepth` is a newtype index into the stack.
- `StackEntry<X>` records one active goal: input, path kind from parent, available depth, required depth, provisional result, cycle heads, overflow flag, cycle-head usages, candidate usages, and nested goals.
- `Stack<X>` wraps an `IndexVec<StackDepth, StackEntry<X>>`.
- Stack helpers include `last`, `last_mut`, `last_mut_with_index`, `next_index`, `push`, `pop`, `cycle_step_kinds`, `iter`, and `find`.
- `Index<StackDepth>` allows direct immutable indexing by stack depth.

## Control flow

The parent `SearchGraph` pushes a `StackEntry` before computing a goal and pops it after computation or rerun. Cycle detection calls `find` to locate an existing input on the stack. Cycle classification calls `cycle_step_kinds` to inspect path kinds from the cycle head to the current top. Lazy parent updates use `last_mut_with_index` to mutate only the top entry.

In debug builds, `push` panics if the input already exists in the active stack, preserving the invariant that repeated input detection should happen through explicit cycle handling rather than by pushing duplicate entries.

## Dependencies

The file depends on `rustc_index::IndexVec` and types from `search_graph::mod`: `AvailableDepth`, `CandidateHeadUsages`, `Cx`, `CycleHeads`, `HeadUsages`, `NestedGoals`, and `PathKind`.

## Integration points

`SearchGraph` is the sole intended consumer. The stack separates storage mechanics from the main cycle/caching algorithms in `mod.rs`, while preserving access to all per-goal state needed by global cache invalidation and provisional cache rebasing.

## Risks

Only the last stack entry is expected to be mutable during normal evaluation; mutating deeper entries directly would break lazy update assumptions. `pop` unwraps and assumes balanced push/pop. The duplicate input debug assertion is not a release-mode guard, so correctness still depends on `SearchGraph::check_cycle_on_stack` running before push.

## Test/build signals

Search graph cycle tests cover this indirectly. Debug builds are useful for catching duplicate pushes. Tests involving deep recursive goals, nested candidate evaluation, and cycle-path classification exercise stack indexing and path iteration.
