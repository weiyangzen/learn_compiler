# Research: sources/rust/compiler/rustc_mir_dataflow/src/impls/mod.rs

## Purpose

`impls/mod.rs` groups and re-exports the concrete dataflow analyses provided by `rustc_mir_dataflow`.

## Important APIs and Data Structures

- Private modules: `borrowed_locals`, `initialized`, `liveness`, and `storage_liveness`.
- Re-exports include `MaybeBorrowedLocals`, `borrowed_locals`, initialized/uninitialized/ever-initialized analyses and domains, liveness analyses and `DefUse`, and storage-liveness analyses/helpers.

## Control Flow

The file contains no runtime control flow. It defines module boundaries and public API surface for the analysis implementations.

## Dependencies

It depends on the sibling analysis modules compiling successfully and exposes their selected public items.

## Integration Points

`lib.rs` publicly exposes `impls`, while callers import common analyses from `rustc_mir_dataflow::impls`. `rustc_peek.rs` imports `MaybeInitializedPlaces`, `MaybeUninitializedPlaces`, and `MaybeLiveLocals` from here.

## Risks

Removing or renaming re-exports can break external compiler crates or tools. Adding exports should respect the crate-level warning in `lib.rs` about public `use` directives.

## Test and Build Signals

The primary signal is successful compilation of downstream rustc crates that import these analyses. API changes may also show up in MIR transform build failures.
