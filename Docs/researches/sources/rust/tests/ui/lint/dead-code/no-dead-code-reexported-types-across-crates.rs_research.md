# Research: sources/rust/tests/ui/lint/dead-code/no-dead-code-reexported-types-across-crates.rs

## Purpose
Exercises the `dead_code` lint for a narrow item reachability pattern, ensuring rustc warns or stays silent for the constructs in this file. This source is a dead_code lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Lint knobs referenced: lint dead_code
- Declared Rust items include fn main.

## Control Flow
- Compiletest first applies directives such as check-pass, aux-build:no-dead-code-reexported-types-across-crates.rs.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.

## Dependencies
- extern crate no_dead_code_reexported_types_across_crates
- use bug_lib::ExposedType
- use bug_lib::new
- aux-build no-dead-code-reexported-types-across-crates.rs
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.
- Uses compiletest auxiliary-build support, so changes to companion crate names or exported symbols can affect this test.

## Risks
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: check-pass, aux-build:no-dead-code-reexported-types-across-crates.rs.
- Passing signal is successful compiletest execution under the selected mode and target filters.
