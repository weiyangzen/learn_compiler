# Research: sources/rust/src/tools/clippy/clippy_lints/src/derive/unsafe_derive_deserialize.rs

## Purpose
This helper implements `UNSAFE_DERIVE_DESERIALIZE`, warning when a type derives `serde::Deserialize` while its inherent impls contain unsafe functions or user-provided unsafe blocks.

## Important APIs/Data Structures
The main API is `pub(super) fn check`. `UnsafeVisitor` is a nested HIR visitor that short-circuits with `ControlFlow::Break` when it finds unsafe function headers or unsafe blocks.

## Control Flow
The check confirms the current trait path matches `serde::Deserialize`, the self type is an ADT, and the lint is not allowed on the ADT. It walks all inherent impls for the ADT and emits if any contain unsafe code. The visitor ignores unsafe blocks originating from the `pin!` macro.

## Dependencies
It depends on `clippy_utils::paths::SERDE_DESERIALIZE`, lint allow checks, rustc inherent-impl lookup, nested HIR visitation, unsafe block metadata, and macro diagnostic items.

## Integration Points
`derive/mod.rs` calls this helper only for automatically derived impls. The diagnostic points users toward manual `Deserialize` implementations when unsafe invariants may exist.

## Risks
The lint uses unsafe presence as a heuristic for invariants; not every unsafe method implies deserialization unsoundness, and unsafe code outside inherent impls may be missed. Macro-origin unsafe blocks are filtered selectively.

## Test/Build Signals
Tests should cover derived serde deserialize with unsafe inherent functions, unsafe blocks, safe impls, allowed lint levels, `pin!` macro unsafe blocks, non-serde traits named similarly, and generated/expanded code.
