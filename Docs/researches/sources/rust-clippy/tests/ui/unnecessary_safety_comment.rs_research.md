# Research: sources/rust-clippy/tests/ui/unnecessary_safety_comment.rs

## Purpose

This UI test exercises `clippy::unnecessary_safety_comment` on safety comments attached to code that is not an unsafe block, while preserving meaningful unsafe documentation contexts.

## Important APIs/Data Structures

Primary lint surface: `clippy::undocumented_unsafe_blocks`, `clippy::unnecessary_safety_comment`, `clippy::let_unit_value`, `clippy::missing_safety_doc` and related diagnostics. Functions: `unnecessary_on_stmt_and_expr`, `bar`, `main`, `point_to_five`, `main`. Structs: `Struct`. Enums: `Enum`. Traits: `T`. Macros: `no_safety_comment`, `with_safety_comment`, `foo`. Modules: `unsafe_items_invalid_comment`, `module`, `unnecessary_from_macro`, `issue_10084`, `issue_12048`, `issue16553`, `blah`.

## Control Flow

`main` drives the primary positive and negative examples; modules such as `unsafe_items_invalid_comment`, `module`, `unnecessary_from_macro`, `issue_10084`, and 3 more isolate issue regressions and non-lint cases; macros `no_safety_comment`, `with_safety_comment`, `foo` create expansion-boundary cases; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 9 `//~` annotations.

## Dependencies

Dependencies are limited to the Rust standard library/prelude plus the Clippy UI harness.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_safety_comment.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe; unsafe code and raw pointers make automatic suggestions higher risk.

## Test/Build Signals

Important signals: 9 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_safety_comment` (9). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
