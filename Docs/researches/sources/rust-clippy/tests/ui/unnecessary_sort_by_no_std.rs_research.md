# Research: sources/rust-clippy/tests/ui/unnecessary_sort_by_no_std.rs

## Purpose

This no-std companion verifies `clippy::unnecessary_sort_by` behavior outside `std`, checking that diagnostics avoid unavailable APIs.

## Important APIs/Data Structures

Primary lint surface: `clippy::unnecessary_sort_by`, `clippy::unnecessary_sort_by`. Functions: `issue_11524`, `issue_11524_2`. Imports and extern crates include `alloc`, `alloc::vec`, `alloc::vec::Vec`.

## Control Flow

the file is evaluated top to bottom by the UI harness as a focused compile fixture. Expected diagnostics are encoded with 2 `//~` annotations.

## Dependencies

UI directives/features: `[no_std`. Code dependencies are local/std paths or listed extern crates: `alloc`, `alloc::vec`, `alloc::vec::Vec`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_sort_by_no_std.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

library availability differs under `no_std`, so suggestions must avoid unavailable APIs.

## Test/Build Signals

Important signals: no-std mode; 2 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_sort_by` (2). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
