# Research: sources/rust/compiler/rustc_trait_selection/src/traits/query/method_autoderef.rs

## Purpose

`method_autoderef.rs` is a compatibility re-export module for method autoderef query result types. It does not implement autoderef logic directly; it exposes the query data structures from `rustc_middle::traits::query` through the `rustc_trait_selection::traits::query` module tree.

## Important APIs/Data Structures

- Re-exported types:
  - `CandidateStep`
  - `MethodAutoderefBadTy`
  - `MethodAutoderefStepsResult`

## Control Flow

There is no local control flow. Importing this module makes the listed rustc-middle query types available to callers under this crate's trait query namespace.

## Dependencies

- Depends only on `rustc_middle::traits::query`.

## Integration Points

- Included by `traits/query/mod.rs` as `pub mod method_autoderef`.
- Supports callers that expect method autoderef query types to be reachable through the trait-selection query interface.

## Risks

- Because this file is only a re-export, the main risk is API drift: removing or renaming the rustc-middle types breaks this facade.
- Adding behavior here would be surprising because query logic is expected to live in providers or consumers, not this module.

## Test/Build Signals

- Build failures from unresolved imports are the primary signal.
- Method resolution and autoderef tests exercise the underlying data types, but not logic in this file.
