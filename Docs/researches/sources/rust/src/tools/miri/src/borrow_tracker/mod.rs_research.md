# Research: sources/rust/src/tools/miri/src/borrow_tracker/mod.rs

## Purpose

This module defines the shared borrow-tracking facade used by Miri. It abstracts over Stacked Borrows and Tree Borrows, manages pointer tags/protectors, provides per-frame/per-allocation state, and routes memory hooks to the selected model.

## Important APIs/Data Structures

- `AccessKind` distinguishes read and write access.
- `BorTag(NonZero<u64>)` is the pointer-tag identifier with creation, access, successor, and debug formatting helpers.
- `FrameState` stores protected tags for a call frame.
- `GlobalStateInner` stores the active borrow model, retag mode, next tag, root tags, protected tags, and tracked pointer tags.
- `ProtectorKind` distinguishes weak and strong protectors.
- `BorrowTrackerMethod` selects `StackedBorrows` or `TreeBorrows(TreeBorrowsParams)`.
- `AllocState` wraps per-allocation state for either model.

## Control Flow

Global state initialization records the selected model and tracked tags. New allocations instantiate either `Stacks` or `Tree`. Eval-context extension methods dispatch retagging, protectors, exposing tags, debug names, borrow-state printing, and stack-pop handling to the active model. Memory read/write/deallocation hooks on `AllocState` call the corresponding model implementation before the underlying memory operation proceeds.

## Dependencies

The module depends on rustc allocation/type types, Miri machine/interpreter traits, `FxHashMap/FxHashSet`, `SmallVec`, and sibling `stacked_borrows` and `tree_borrows` modules.

## Integration Points

Miri memory operations call `before_memory_read`, `before_memory_write`, and `before_memory_deallocation`. Function call/return handling uses `FrameState` and `on_stack_pop` to release protectors. CLI options in `bin/miri.rs` select the method and Tree Borrows parameters.

## Risks

Dispatch must match the stored `AllocState`; helper methods panic if the wrong borrow model is accessed. Protected tags must be visited for provenance GC correctness. `new_ptr` unwraps on tag exhaustion, so tag space is assumed effectively sufficient. Disabling validation disables borrow tracking because retags are validation-driven.

## Test/Build Signals

Signals include the Stacked Borrows and Tree Borrows UI test suites, tests for `-Zmiri-disable-stacked-borrows`, `-Zmiri-tree-borrows`, tracked pointer tags, protector behavior on function return, and provenance GC.
