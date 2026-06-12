# Research: sources/rust/compiler/rustc_mir_transform/src/erase_deref_temps.rs

## Purpose
`erase_deref_temps.rs` implements a required cleanup pass that removes MIR-only dereference temporary markers before later runtime MIR processing. It converts `DerefTemp` locals back into ordinary locals and rewrites `Rvalue::CopyForDeref` into a normal copy without retagging.

## Important APIs and Data Structures
- `EraseDerefTemps` is the required `MirPass`.
- `EraseDerefTempsVisitor` implements `MutVisitor`.
- `visit_rvalue` rewrites `Rvalue::CopyForDeref(place)` into `Rvalue::Use(Operand::Copy(place), WithRetag::No)`.
- `visit_local_decl` checks `local_decl.is_deref_temp()` and replaces crate-local `LocalInfo` with `LocalInfo::Boring`.

## Control Flow
`run_pass` creates the visitor and calls `visit_body_preserves_cfg`, so the pass only mutates local declarations and rvalues. No basic blocks, edges, terminators, or statements are inserted or removed.

## Dependencies
The file depends on MIR visitor infrastructure (`rustc_middle::mir::visit::MutVisitor`), MIR data structures, and `TyCtxt`. It relies on `LocalDecl::is_deref_temp`, crate-local local info mutation, and the semantics of `CopyForDeref`.

## Integration Points
This pass sits after earlier MIR phases that use deref temps and before runtime MIR phases that should no longer contain `CopyForDeref`. `elaborate_drops.rs` still recognizes deref temps while handling some untracked drop cases, so ordering around drop elaboration matters.

## Risks
The key semantic detail is `WithRetag::No`: the rewritten copy may involve mutable references that should not be treated as ordinary copyable values for retagging purposes. Accidentally using `WithRetag::Yes` could alter aliasing semantics. Because the pass preserves CFG, risks are localized to local metadata and rvalue semantics.

## Test and Build Signals
Signals are MIR validation failures for surviving `CopyForDeref` in runtime MIR and MIR-opt diffs showing deref temp metadata erased. Tests should cover mutable-reference deref temporaries to ensure no retag is introduced.
