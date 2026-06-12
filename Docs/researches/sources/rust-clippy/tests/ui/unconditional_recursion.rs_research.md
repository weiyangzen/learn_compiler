# Research: sources/rust-clippy/tests/ui/unconditional_recursion.rs

## Purpose

This UI test exercises `clippy::unconditional_recursion` on trait methods, inherent methods, helper functions, default construction, equality operators, macros, nested calls, and cases that should avoid false positives.

## Important APIs/Data Structures

Primary lint surface: `clippy::unconditional_recursion`, `clippy::partialeq_ne_impl`, `clippy::default_constructed_unit_structs`, `clippy::only_used_in_recursion` and related diagnostics. Functions: `ne`, `eq`, `ne`, `eq`, `ne`, `eq`, `ne`, `eq`, and 36 more. Structs: `S`, `S2`, `S3`, `Bar`, `S4`, `S5`, `S6`, `S7`, and 17 more. Enums: `Foo`, `Foo2`, `Foo3`, `Foo4`, `Foo5`, `E`. Macros: `impl_partial_eq`. Modules: `issue12154`.

## Control Flow

`main` drives the primary positive and negative examples; modules such as `issue12154` isolate issue regressions and non-lint cases; macros `impl_partial_eq` create expansion-boundary cases; match expressions cover branch-sensitive diagnostics; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 27 `//~` annotations.

## Dependencies

Dependencies are limited to the Rust standard library/prelude plus the Clippy UI harness.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unconditional_recursion.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe; negative examples are as important as lint hits and guard against false positives.

## Test/Build Signals

Important signals: 27 expected diagnostic annotations. Most common expected diagnostics: `unconditional_recursion` (18), `function` (5), `eq_op` (4). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
