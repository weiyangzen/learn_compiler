# Research: sources/rust-clippy/tests/ui/unnecessary_iter_cloned.rs

## Purpose

This UI test targets `clippy::unnecessary_iter_cloned`, checking iterator chains over cloned or copied items, ownership-sensitive method calls, arrays, slices, and collected values.

## Important APIs/Data Structures

Primary lint surface: `clippy::uninlined_format_args`, `clippy::unnecessary_to_owned`. Functions: `main`, `check_files`, `check_files_vec`, `check_files_ref`, `check_files_mut`, `check_files_ref_mut`, `check_files_self_and_arg`, `check_files_mut_path_buf`, and 6 more. Structs: `Test`. Enums: `FileType`. Modules: `issue_12821`.

## Control Flow

`main` drives the primary positive and negative examples; modules such as `issue_12821` isolate issue regressions and non-lint cases; match expressions cover branch-sensitive diagnostics; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 5 `//~` annotations.

## Dependencies

Dependencies are limited to the Rust standard library/prelude plus the Clippy UI harness.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_iter_cloned.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

negative examples are as important as lint hits and guard against false positives.

## Test/Build Signals

Important signals: 5 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_to_owned` (5). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
