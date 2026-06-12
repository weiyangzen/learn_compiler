# Research: sources/rust/tests/ui/lint/auxiliary/lints-in-foreign-macros.rs

## Purpose
Exercises rustc lint behavior for `lints_in_foreign_macros` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Declared Rust items include macro_rules! bar, macro_rules! baz, macro_rules! baz2.
- Macro expansion is part of the API surface being linted or used by an auxiliary crate.

## Control Flow
- The crate is library-like or auxiliary; compiletest consumes its declarations from another test or checks diagnostics during compilation.

## Dependencies
- Depends on rustc lint passes and compiletest expected-output comparison.
- Uses standard library APIs or marker/types visible in the source.

## Integration Points
- Serves as an auxiliary crate; its public items/macros/exports are compiled for another UI test rather than as the primary assertion file.
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.

## Test/Build Signals
- The build signal is compiletest acceptance of this source under the surrounding UI test harness defaults.
