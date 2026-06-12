# Research: sources/rust/tests/ui/lint/force-warn/ice-free.rs

## Purpose
Exercises `--force-warn` behavior and its precedence relative to source attributes, lint groups, cap-lints, or default lint levels. This source is a force-warn lint level UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Declared Rust items include fn main.

## Control Flow
- Compiletest first applies directives such as compile-flags: --force-warn pub_use_of_private_extern_crate, check-pass, expected diagnostic: ^ warning: extern crate `core` is private, expected diagnostic: | warning: this was previously accepted by the compiler.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- extern crate core
- compile-flags --force-warn pub_use_of_private_extern_crate
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: compile-flags: --force-warn pub_use_of_private_extern_crate, check-pass.
- Expected diagnostics include expected ^ warning: extern crate `core` is private, expected | warning: this was previously accepted by the compiler.
- Passing signal is successful compiletest execution under the selected mode and target filters.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
