# Research: sources/rust/tests/ui/lint/keyword-idents/multi-file.rs

## Purpose
Exercises rustc lint behavior for `multi_file` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![deny(keyword_idents)]
- Lint knobs referenced: lint keyword_idents
- Declared Rust items include fn main, mod multi_file_submod.

## Control Flow
- Compiletest first applies directives such as edition: 2015, known-bug: #132218, check-pass (known bug; should be check-fail).
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.

## Dependencies
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.

## Test/Build Signals
- Compiletest directives: check-pass (known bug; should be check-fail).
- A known-bug directive indicates the current compiler behavior is intentionally tracked rather than treated as an ordinary pass/fail baseline.
- Passing signal is successful compiletest execution under the selected mode and target filters.
