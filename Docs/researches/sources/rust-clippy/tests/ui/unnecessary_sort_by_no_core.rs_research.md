# Research: sources/rust-clippy/tests/ui/unnecessary_sort_by_no_core.rs

## Purpose

This no-core companion verifies `clippy::unnecessary_sort_by` behavior when core conveniences are unavailable, limiting suggestions accordingly.

## Important APIs/Data Structures

Primary lint surface: the local Clippy UI diagnostic behavior. Functions: `issue_11524`, `issue_11524_2`. Imports and extern crates include `alloc`, `core`, `alloc::vec`, `alloc::vec::Vec`, `mycore::cmp::Ord as _`.

## Control Flow

the file is evaluated top to bottom by the UI harness as a focused compile fixture. It primarily depends on compile success or explicit compiler errors rather than many inline markers.

## Dependencies

UI directives/features: `check-pass`, `[feature(no_core)`, `[no_std`, `[no_core`. Code dependencies are local/std paths or listed extern crates: `alloc`, `core`, `alloc::vec`, `alloc::vec::Vec`, `mycore::cmp::Ord as _`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_sort_by_no_core.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

library availability differs under `no_std`, so suggestions must avoid unavailable APIs; `no_core` removes common traits and helpers, so diagnostics must be conservative; negative examples are as important as lint hits and guard against false positives.

## Test/Build Signals

Important signals: no-std mode; no-core mode; absence of unexpected diagnostics. A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
