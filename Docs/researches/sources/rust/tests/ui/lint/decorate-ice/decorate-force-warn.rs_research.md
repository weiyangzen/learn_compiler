# Research: sources/rust/tests/ui/lint/decorate-ice/decorate-force-warn.rs

## Purpose
Exercises `--force-warn` behavior and its precedence relative to source attributes, lint groups, cap-lints, or default lint levels. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Lint knobs referenced: lint warnings
- Declared Rust items include fn f, fn g.

## Control Flow
- Compiletest first applies directives such as compile-flags: -Dunused_must_use -Awarnings --force-warn unused_must_use --crate-type=lib, check-pass, expected diagnostic: ^ WARN unused return value.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate is library-like or auxiliary; compiletest consumes its declarations from another test or checks diagnostics during compilation.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- compile-flags -Dunused_must_use -Awarnings --force-warn unused_must_use --crate-type=lib
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.

## Test/Build Signals
- Compiletest directives: compile-flags: -Dunused_must_use -Awarnings --force-warn unused_must_use --crate-type=lib, check-pass.
- Expected diagnostics include expected ^ WARN unused return value.
- Passing signal is successful compiletest execution under the selected mode and target filters.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
