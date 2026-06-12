# Research: sources/rust/compiler/rustc_mir_transform/src/remove_unneeded_drops.rs

## Purpose
This required pass removes `Drop` terminators for types that do not need dropping after post-analysis type information is available.

## Important APIs/Data Structures
The pass type is `RemoveUnneededDrops`. It uses `body.typing_env(tcx)`, place type computation, `Ty::needs_drop`, `TerminatorKind::{Drop, Goto}`, and `simplify_cfg`.

## Control Flow
`run_pass` walks mutable basic blocks. For each `Drop`, it computes the place type in the current local declarations and skips if `needs_drop` is true. Otherwise it rewrites the terminator to `Goto { target }` and records that CFG simplification is useful. If any rewrite happened, it calls `simplify_cfg`.

## Dependencies
The file depends on MIR core types, `TyCtxt`, tracing, and `super::simplify::simplify_cfg`.

## Integration Points
It runs after type checking with more precise post-analysis type information than MIR building had, especially for opaque types. It feeds CFG simplification so later passes see simpler control flow.

## Risks
Using the wrong typing environment could misclassify opaque or normalized types. The pass must preserve unwind/replace behavior only when the drop is truly unneeded; otherwise destructor side effects would be lost.

## Test/Build Signals
Signals include MIR diffs for no-drop opaque types, validation after CFG simplification, and runtime tests confirming destructors still run for types that need drop.
