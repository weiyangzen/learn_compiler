# Research: sources/rust-clippy/tests/ui/unnecessary_mut_passed.rs

## Purpose

This UI test targets `clippy::unnecessary_mut_passed` where mutable references are passed to APIs needing only shared references, including methods, traits, and macro-adjacent cases.

## Important APIs/Data Structures

Primary lint surface: `clippy::mut_mut`, `clippy::unnecessary_mut_passed`, `clippy::needless_borrow`, `clippy::double_parens`. Functions: `takes_ref`, `takes_refmut`, `takes_ref_ref`, `takes_refmut_ref`, `takes_ref_refmut`, `takes_refmut_refmut`, `takes_raw_const`, `takes_raw_mut`, and 13 more. Structs: `MyStruct`. Macros: `x`. Modules: `issue11268`.

## Control Flow

`main` drives the primary positive and negative examples; modules such as `issue11268` isolate issue regressions and non-lint cases; macros `x` create expansion-boundary cases; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 18 `//~` annotations.

## Dependencies

Dependencies are limited to the Rust standard library/prelude plus the Clippy UI harness.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_mut_passed.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe.

## Test/Build Signals

Important signals: 18 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_mut_passed` (18). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
