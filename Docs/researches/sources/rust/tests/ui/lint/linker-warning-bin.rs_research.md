# Research: sources/rust/tests/ui/lint/linker-warning-bin.rs

## Purpose
Exercises rustc lint behavior for `linker_warning_bin` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![crate_type = "bin"], #![warn(unused_attributes)], #![allow(linker_messages)]
- Lint knobs referenced: lint linker_messages
- Declared Rust items include fn main.

## Control Flow
- Compiletest first applies directives such as build-pass.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.

## Dependencies
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.
- The test is sensitive to how rustc translates attributes or `-C` options into native linker arguments.

## Risks
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.

## Test/Build Signals
- Compiletest directives: build-pass.
- Passing signal is successful compiletest execution under the selected mode and target filters.
