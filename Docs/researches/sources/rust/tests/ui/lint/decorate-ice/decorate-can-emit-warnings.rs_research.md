# Research: sources/rust/tests/ui/lint/decorate-ice/decorate-can-emit-warnings.rs

## Purpose
Exercises rustc lint behavior for `decorate_can_emit_warnings` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Lint knobs referenced: lint warnings
- Declared Rust items include fn f, fn g.

## Control Flow
- Compiletest first applies directives such as compile-flags: -Dunused_must_use -Awarnings --crate-type=lib, expected diagnostic: ^ ERROR unused return value.
- The crate is library-like or auxiliary; compiletest consumes its declarations from another test or checks diagnostics during compilation.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- compile-flags -Dunused_must_use -Awarnings --crate-type=lib
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.

## Test/Build Signals
- Compiletest directives: compile-flags: -Dunused_must_use -Awarnings --crate-type=lib.
- Expected diagnostics include expected ^ ERROR unused return value.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
