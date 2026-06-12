# Research: sources/rust/tests/ui/lint/fn-ptr-comparisons.rs

## Purpose
Exercises function pointer comparison linting, including direct comparisons, wrapped cases, and known false-positive boundaries. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Linkage/FFI attributes and extern surfaces: extern ABI C, extern ABI C, extern ABI C, extern ABI C, extern ABI C, extern ABI C
- Declared Rust items include struct A, fn test, fn a, fn c, fn args, fn main.

## Control Flow
- Compiletest first applies directives such as check-pass, run-rustfix, expected diagnostic: ^ WARN function pointer comparisons, expected diagnostic: ^ WARN function pointer comparisons, expected diagnostic: ^ WARN function pointer comparisons, expected diagnostic: ^ WARN function pointer comparisons, expected diagnostic: ^ WARN function pointer comparisons, expected diagnostic: ^ WARN function pointer comparisons.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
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
- Expected diagnostics include expected ^ WARN function pointer comparisons, expected ^ WARN function pointer comparisons, expected ^ WARN function pointer comparisons, expected ^ WARN function pointer comparisons, expected ^ WARN function pointer comparisons, expected ^ WARN function pointer comparisons, expected ^ WARN function pointer comparisons, expected ^ WARN function pointer comparisons.
- Passing signal is successful compiletest execution under the selected mode and target filters.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
