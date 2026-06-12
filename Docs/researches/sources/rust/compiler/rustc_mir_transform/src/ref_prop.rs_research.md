# Research: sources/rust/compiler/rustc_mir_transform/src/ref_prop.rs

## Purpose
`ref_prop.rs` implements reference propagation, replacing borrow/deref chains such as `*_ptr` with their original place when stability, liveness, and mutable-borrow uniqueness constraints allow it.

## Important APIs/Data Structures
The pass type is `ReferencePropagation`. Internal structures include `Value<'tcx>` for known pointer targets and `Replacer<'tcx>` for applying substitutions. It uses `SsaLocals`, `StorageLiveLocals`, `MaybeStorageDead`, `DenseBitSet`, `FxHashSet`, and `IndexVec`.

## Control Flow
`run_pass` first converts moves of pointer-typed operands into copies, then repeatedly calls `propagate_ssa` to a fixed point. `propagate_ssa` builds SSA information, computes replacements, applies the visitor, and removes unused definitions after any replacement. `compute_replacement` tracks pointer-producing assignments, identifies constant/stable places, checks pointee liveness with dataflow, computes fully replaceable mutable locals, and records allowed `(Local, Location)` rewrites. `Replacer` updates var debuginfo, statement debuginfo, places with leading derefs, and storage markers for reborrowed references.

## Dependencies
The pass depends on MIR visit APIs, SSA analysis in `crate::ssa`, storage-liveness dataflow in `rustc_mir_dataflow`, and `simplify::remove_unused_definitions`.

## Integration Points
It is enabled at MIR opt level 2 and runs as an optimization on runtime MIR. It interacts with later simplification by exposing direct places and deleting now-unused pointer temporaries.

## Risks
The file documents three critical correctness rules: place stability, pointer liveness, and mutable uniqueness. Violating any can introduce dangling accesses or break `&mut` aliasing guarantees. Debuginfo rewriting must remain consistent with place substitution.

## Test/Build Signals
Relevant tests include MIR optimization diffs for borrow/deref chains, Miri/UB-sensitive aliasing cases, storage-lifetime cases, debuginfo stability, and validation after fixed-point cleanup.
