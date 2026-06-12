# Research: sources/rust/tests/ui/include-macros/same-file-in-two-crates.rs

## Purpose

`sources/rust/tests/ui/include-macros/same-file-in-two-crates.rs` is a passing UI test in the Rust compiler UI suite focused on `include!`, `include_str!`, and `include_bytes!` macro handling. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `same-file-in-two-crates.rs`.

## Important APIs and Data Structures

- External crate entries: `same_file_in_two_crates_aux`.
- Functions and entry points include `foo`.

## Control Flow

The file is compiled as a crate root or auxiliary crate; rustc processes attributes, expands macros, builds modules/imports, and then type-checks the reachable items. Macro expansion is part of the tested path, so generated items/imports must be resolved with the intended hygiene and expansion ordering. Name resolution walks extern prelude entries, `extern crate` aliases, nested `use` trees, glob imports, and local module scopes before diagnostics or lint checks are emitted.

## Dependencies

- Auxiliary crates declared by directives: `aux-build:same-file-in-two-crates-aux.rs`.
- The source names external crates or built-in crates such as `same_file_in_two_crates_aux`.
- It depends on rustc include-macro file loading and relative-path normalization.
- Compile flags affect the test: `compile-flags: --crate-type=rlib`.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a passing UI test. The crate builds against auxiliary test crates before the primary compile step. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the `include!`, `include_str!`, and `include_bytes!` macro handling regression signal or invalidate expected diagnostics.
- Macro hygiene and expansion timing can mask regressions if generated spans or names are simplified.

## Test and Build Signals

- Primary signal: compiletest should classify this as a passing UI test and compare any expected diagnostics/output for `sources/rust/tests/ui/include-macros/same-file-in-two-crates.rs`.
- Relevant compile flags: `compile-flags: --crate-type=rlib`.
- Auxiliary build prerequisites: `aux-build:same-file-in-two-crates-aux.rs`.
- A successful run/check/build without stderr drift is the expected outcome.
