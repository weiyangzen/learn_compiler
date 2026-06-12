# Research: sources/rust/tests/ui/lint/known-tool-in-submodule/submodule.rs

## Purpose
Exercises rustc lint behavior for `submodule` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Declared Rust items include fn foo.

## Control Flow
- Compiletest first applies directives such as ignore-auxiliary (used by `./root.rs`).
- The crate is library-like or auxiliary; compiletest consumes its declarations from another test or checks diagnostics during compilation.

## Dependencies
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.

## Test/Build Signals
- Compiletest directives: ignore-auxiliary (used by `./root.rs`).
