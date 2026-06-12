# Research: sources/rust/compiler/rustc_mir_dataflow/src/lib.rs

## Purpose

`lib.rs` is the crate root for `rustc_mir_dataflow`. It enables required nightly features, declares modules, and defines the public re-export surface for dataflow framework and drop-flag helpers.

## Important APIs and Data Structures

- Public re-exports include `Analysis`, direction markers, `Results`, `ResultsCursor`, visitors, `GenKill`, `JoinSemiLattice`, `MaybeReachable`, graphviz/fmt/lattice modules, and drop-flag helper functions.
- Public modules include `debuginfo`, `impls`, `move_paths`, `points`, `rustc_peek`, and `value_analysis`.
- Private modules include `drop_flag_effects`, `errors`, `framework`, and `un_derefer`.
- `MoveDataTypingEnv<'tcx>` pairs gathered `MoveData` with a `ty::TypingEnv`.

## Control Flow

This file has no runtime control flow. It establishes crate composition and public API forwarding.

## Dependencies

It depends on `rustc_middle::ty` and all declared local modules. Feature gates include associated type defaults, deref patterns, exact-size iterator `is_empty`, buffered files, never type, and try blocks.

## Integration Points

Other rustc crates import dataflow APIs through this crate root or through `impls`. The comment warns that public `use` directives may be consumed by external tools and should be changed cautiously.

## Risks

Re-export churn is a compatibility risk for compiler-internal users and tools. Feature gate changes can break compilation if the Rust compiler source version changes.

## Test and Build Signals

The strongest signal is successful compilation of `rustc_mir_dataflow` and downstream crates like `rustc_mir_transform`. Public API regressions surface as unresolved imports in compiler crates or tools.
