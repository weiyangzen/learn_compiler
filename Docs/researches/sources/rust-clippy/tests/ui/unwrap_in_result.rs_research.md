# Research: sources/rust-clippy/tests/ui/unwrap_in_result.rs

## Purpose

This UI test targets `clippy::unwrap_in_result`, detecting unwrap or expect inside functions returning `Result` or `Option` where error propagation should be explicit.

## Important APIs/Data Structures

Primary lint surface: `clippy::unwrap_in_result`, `clippy::ok_expect`. Functions: `good_divisible_by_3`, `bad_divisible_by_3`, `example_option_expect`, `in_closure`, `in_static_inside_fn`, `type_relative_unwrap`, `main`. Structs: `A`. Macros: `mac`.

## Control Flow

`main` drives the primary positive and negative examples; macros `mac` create expansion-boundary cases; match expressions cover branch-sensitive diagnostics; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 9 `//~` annotations.

## Dependencies

Dependencies are limited to the Rust standard library/prelude plus the Clippy UI harness.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unwrap_in_result.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe; negative examples are as important as lint hits and guard against false positives.

## Test/Build Signals

Important signals: 9 expected diagnostic annotations. Most common expected diagnostics: `unwrap_in_result` (9). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
