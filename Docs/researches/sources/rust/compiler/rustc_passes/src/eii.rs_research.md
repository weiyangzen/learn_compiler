# Research: sources/rust/compiler/rustc_passes/src/eii.rs

## Purpose
This file checks externally implementable items, or EIIs. It ensures that explicit implementations are unique across the dependency graph and, for final artifacts, that each declared EII has an available implementation.

## Important APIs/data structures
`CheckingMode` distinguishes `CheckDuplicates` for rlib-only outputs from `CheckExistence` for final outputs such as binaries or dylibs. Local helper structs `FoundImpl` and `FoundEii` group each declaration, its declaring crate, and its implementation map. `FxIndexMap<DefId, FoundEii>` preserves deterministic iteration while merging crate metadata.

## Control flow
`check_externally_implementable_items` determines the checking mode from crate types, then iterates all upstream crates and `LOCAL_CRATE`, querying `tcx.externally_implementable_items(cnum)`. It merges declarations and implementations by foreign-item `DefId`. For each EII, implementations are partitioned into default and explicit sets. Multiple explicit implementations emit `DuplicateEiiImpls`; multiple defaults currently produce a delayed bug. If no implementation exists and the crate is producing a final artifact, it emits `EiiWithoutImpl`. If the chosen implementation is local, the pass reaches the point where generation could occur, currently represented by a debug trace.

## Dependencies
The file depends on HIR EII attribute data (`EiiDecl`, `EiiImpl`), crate-type configuration, `TyCtxt` metadata queries, `FxIndexMap`, crate names/spans, and diagnostics in `errors.rs`.

## Integration points
`lib.rs` assigns `providers.check_externally_implementable_items` directly to this function. The pass integrates with attribute collection elsewhere, metadata loading from dependencies, and codegen/linkage expectations for symbols that may alias foreign items.

## Risks
The model relies on a global view of dependency EIIs. Duplicate defaults are not fully handled and use a delayed bug. Only the first two explicit conflicts are primary labels, with additional crates summarized. Because rlibs defer existence checks, missing implementations may surface only in downstream final crates.

## Test/build signals
Useful tests create dependency graphs with zero, one default, one explicit, and multiple explicit EII implementations, plus rlib-only versus executable crate types. Build signals include deterministic duplicate diagnostics and no delayed bug for supported default scenarios.
