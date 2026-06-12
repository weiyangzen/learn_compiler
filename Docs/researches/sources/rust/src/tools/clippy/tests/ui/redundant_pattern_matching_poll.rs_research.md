# Research: sources/rust/src/tools/clippy/tests/ui/redundant_pattern_matching_poll.rs
## Purpose
- This source is a focused Clippy UI coverage for `redundant_pattern_matching`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 14 expects `redundant_pattern_matching` near `if let Pending = Pending::<()> {}`; line 17 expects `redundant_pattern_matching` near `if let Ready(_) = Ready(42) {}`; line 20 expects `redundant_pattern_matching` near `if let Ready(_) = Ready(42) {`; line 28 expects `redundant_pattern_matching` near `if matches!(Ready(42), Ready(_)) {}`.

## Important APIs/Data Structures
- Primary lint surface: `redundant_pattern_matching`.
- Suppressed helper lints: `needless_bool`, `needless_ifs`, `match_like_matches_macro`, `equatable_if_let`, `if_same_then_else`.
- Imports and external crates: `use std::task::Poll::{self, Pending, Ready}`.
- Defined functions, types, constants, or macros include `main`, `gen_poll`, `foo`, `bar`, `poll_const`, `fn`.
- Important APIs and operations exercised include `main`, `Ready`, `foo`, `bar`, `matches!`, `is_pending`, `is_ready`, `poll_const`, `gen_poll`.

## Control Flow
- Uses Option/Result/Poll-style control flow with branches, matches, and early returns to validate simplification lints without changing semantics.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- Rust dependencies are visible through imports: `use std::task::Poll::{self, Pending, Ready}`.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- External surface in this file is limited to `use std::task::Poll::{self, Pending, Ready}`.

## Risks
- Macro expansion spans are part of the fixture; moving code across expansion boundaries may create or suppress diagnostics.
- Expected behavior is tied to ``redundant_pattern_matching``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 20 `//~` expectation marker(s) for `redundant_pattern_matching`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

