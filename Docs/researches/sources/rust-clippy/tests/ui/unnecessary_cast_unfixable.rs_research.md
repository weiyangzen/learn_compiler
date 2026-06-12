# Research: sources/rust-clippy/tests/ui/unnecessary_cast_unfixable.rs

## Purpose

This companion fixture keeps `clippy::unnecessary_cast` diagnostics that are valid but not rustfix-safe, especially pointer inference and nested raw pointer projection cases.

## Important APIs/Data Structures

Primary lint surface: `clippy::unnecessary_cast`. Functions: `main`, `query`. Structs: `Vtbl`, `TearOff`. Modules: `issue11113`.

## Control Flow

`main` drives the primary positive and negative examples; modules such as `issue11113` isolate issue regressions and non-lint cases; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 2 `//~` annotations.

## Dependencies

UI directives/features: `no-rustfix`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_cast_unfixable.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

unsafe code and raw pointers make automatic suggestions higher risk; the fixture explicitly disables rustfix, so suggestions may overlap or be intentionally non-machine-applicable.

## Test/Build Signals

Important signals: rustfix disabled; 2 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_cast` (2). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
