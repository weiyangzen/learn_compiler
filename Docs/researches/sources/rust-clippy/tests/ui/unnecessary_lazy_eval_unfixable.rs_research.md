# Research: sources/rust-clippy/tests/ui/unnecessary_lazy_eval_unfixable.rs

## Purpose

This companion fixture covers lazy-evaluation diagnostics that should remain unfixable because closure bodies or source spans make automatic rewriting unsafe.

## Important APIs/Data Structures

Primary lint surface: `clippy::unnecessary_lazy_evaluations`, `clippy::unnecessary_literal_unwrap`. Functions: `main`, `issue11672`. Structs: `Deep`, `SomeStruct`, `E`. Modules: `e`.

## Control Flow

`main` drives the primary positive and negative examples; modules such as `e` isolate issue regressions and non-lint cases. Expected diagnostics are encoded with 4 `//~` annotations.

## Dependencies

UI directives/features: `no-rustfix`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_lazy_eval_unfixable.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

the fixture explicitly disables rustfix, so suggestions may overlap or be intentionally non-machine-applicable.

## Test/Build Signals

Important signals: rustfix disabled; 4 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_lazy_evaluations` (4). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
