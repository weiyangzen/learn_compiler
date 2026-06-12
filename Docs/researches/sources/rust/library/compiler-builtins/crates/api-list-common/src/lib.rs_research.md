# Research: sources/rust/library/compiler-builtins/crates/api-list-common/src/lib.rs

## Purpose

This crate is the shared, typed source of truth for compiler-builtins and libm operation metadata used by tests, procedural macros, utilities, and generated API checks.

## Important APIs/Data Structures

`NestedOp` describes compact groups of function names with common Rust and optional C signatures. `OpScope` distinguishes public libm, private libm, and compiler-builtins APIs. `Ty`, `Group`, `Signature`, and `MathOpInfo` model argument and return types, grouping, and callable paths. `ALL_OPERATIONS_NESTED` is the hand-maintained table, while `ALL_OPERATIONS` is a sorted `LazyLock<Vec<MathOpInfo>>` flat expansion.

## Control Flow

`ALL_OPERATIONS` iterates the nested table, derives a test group from the first floating argument or return value, substitutes `c_sig` with `rust_sig` when no separate C ABI is needed, builds a path from `OpScope::path_root`, then sorts by function name. `Ty::effective_bits`, `Ty::group`, `Ty::is_float`, and `Display` provide downstream formatting and generator sizing hints.

## Dependencies

The file depends only on `std::fmt` and `std::sync::LazyLock`. Its data is consumed by sibling crates such as `libm-macros`, `libm-test`, `update-api-list`, and utilities in the compiler-builtins workspace.

## Integration Points

This is the integration hub for every operation-aware tool in this subset. Adding, removing, renaming, or retyping an operation affects macro expansion, benchmark lists, domain selection, musl comparison routing, and API coverage checks.

## Risks

`OpScope::LibmPrivate::path_root` is still `todo!()`, so private libm operations cannot be safely expanded into paths. Signature mismatches here propagate widely and can become compile failures or unsound FFI calls elsewhere. The nested lists must remain sorted and duplicate-free.

## Test/Build Signals

Unit tests check that nested function lists are sorted and that flattened names and paths are unique. Broader build signals are successful compilation of `libm-macros`, `libm-test`, util commands, and any tidy/API-list tests that use this metadata.
