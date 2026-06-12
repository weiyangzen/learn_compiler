# Research: sources/rust/tests/ui/lint/improper-ctypes/mustpass-134060.rs

## Purpose
Exercises FFI type-layout validation lints for extern declarations or exported ABI surfaces using the concrete types declared in this file. This source is a FFI safety lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![crate_type = "lib"]
- Linkage/FFI attributes and extern surfaces: extern ABI C
- Declared Rust items include trait Foo, impl bug from, fn foo_, fn uses.

## Control Flow
- Compiletest first applies directives such as check-pass, expected diagnostic: ^ WARN `extern` fn uses type `()`, which is not FFI-safe.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate is library-like or auxiliary; compiletest consumes its declarations from another test or checks diagnostics during compilation.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: check-pass.
- Expected diagnostics include expected ^ WARN `extern` fn uses type `()`, which is not FFI-safe.
- Passing signal is successful compiletest execution under the selected mode and target filters.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
