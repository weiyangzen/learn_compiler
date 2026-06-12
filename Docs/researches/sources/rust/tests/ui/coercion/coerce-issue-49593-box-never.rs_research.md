# Research: sources/rust/tests/ui/coercion/coerce-issue-49593-box-never.rs

## Purpose
This source is a focused Rust UI regression for type coercion, unsizing, reborrow, and least-upper-bound behavior. It targets coerce issue box never regression for issue 49593, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `raw_ptr`, `foo`, `foo_raw_ptr`, `main`. Compiler-facing constructs include `unsizing coercions`, `dynamic trait objects`, `mutability-sensitive coercions`, `box/smart pointer coercions`, `function item or pointer coercions`, `never type coercions`. Enabled unstable features: `never_type`.

## Control Flow
The test enters through `main`; then lets expression typing attempt coercions at argument, return, assignment, array, or LUB sites; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
Imports: `std::error::Error`, `std::mem`. Feature gates: `never_type`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for type coercion, unsizing, reborrow, and least-upper-bound behavior. Compiletest directives steer the harness with `revisions: e2021 e2024`, `[e2021] edition: 2021`, `[e2024] edition: 2024`, `[e2024] check-pass`. Coercion integration points include expected-type propagation, autoderef/autoref, unsizing, trait object normalization, and LUB computation.

## Risks
The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Coercion behavior is affected by expected-type propagation order and may change when inference fallback or trait object rules change.

## Test/Build Signals
`check-pass` indicates the file should type-check without diagnostics.
