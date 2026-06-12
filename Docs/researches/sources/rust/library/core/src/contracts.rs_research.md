# Research: sources/rust/library/core/src/contracts.rs

## Purpose

`contracts.rs` is the small unstable core module that exposes contract attribute macros and one compiler lang item used by contract lowering. It supports the experimental `#[requires]` and `#[ensures]` contract feature.

## Important APIs and Data Structures

- `requires` and `ensures` are reexports of `crate::macros::builtin::contracts_requires` and `contracts_ensures`.
- `build_check_ensures<Ret, C>(cond: C) -> C` is a const identity function over an ensures predicate closure.
- `build_check_ensures` is tagged as `#[lang = "contract_build_check_ensures"]`.

## Control Flow

The module itself performs no contract checking. Attribute macro expansion and compiler lowering use these exported items. `build_check_ensures` returns the predicate closure unchanged, letting lowering insert a call that carries the intended return type relationship when users omit explicit return-value types in an `#[ensures]` predicate.

## Dependencies

The file depends on built-in macro definitions under `crate::macros::builtin` and on compiler recognition through the contracts lang item. It also uses feature gates `contracts_internals` and `contracts` for unstable exposure and const checking.

## Integration Points

Rustc contract expansion integrates with this module when lowering `#[requires]` and `#[ensures]`. The helper exists because explicit type annotation generation is hard in the current lowering path, while a typed function call is straightforward for rustc to emit.

## Risks

This is unstable compiler-facing API, so mismatches between macro expansion, const checking, and lang-item signatures can break contract compilation. The helper must remain an identity over the condition closure; changing semantics would affect lowered code. The comments note that const checking uses the user-facing `contracts` feature rather than only the perma-unstable internal feature, so feature-gate drift is a risk.

## Test/Build Signals

Build signals include rustc recognizing `contract_build_check_ensures`, successful compilation of `#[requires]` and `#[ensures]` uses, and const-checking behavior under the `contracts` feature. Tests should cover ensures predicates that omit return type annotations and macro expansion paths that import `core::contracts::{requires, ensures}`.
