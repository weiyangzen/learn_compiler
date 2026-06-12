# Research: sources/rust/tests/ui/lint/dangling-pointers-from-locals.rs

## Purpose
Exercises dangling pointer diagnostics for addresses or raw pointers derived from temporaries and local values. This source is a dangling pointer lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Declared Rust items include struct Zst, struct Adt, const X, const u8, const u8, const u8, const u8, const u8, const u8, const u8.

## Control Flow
- Compiletest first applies directives such as check-pass, expected diagnostic: ^ WARN dangling pointer, expected diagnostic: ^ WARN dangling pointer, expected diagnostic: ^ WARN dangling pointer, expected diagnostic: ^ WARN dangling pointer, expected diagnostic: ^ WARN dangling pointer, expected diagnostic: ^ WARN dangling pointer, expected diagnostic: ^ WARN dangling pointer.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- Depends on rustc lint passes and compiletest expected-output comparison.
- Uses standard library APIs or marker/types visible in the source.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.

## Test/Build Signals
- Compiletest directives: check-pass.
- Expected diagnostics include expected ^ WARN dangling pointer, expected ^ WARN dangling pointer, expected ^ WARN dangling pointer, expected ^ WARN dangling pointer, expected ^ WARN dangling pointer, expected ^ WARN dangling pointer, expected ^ WARN dangling pointer, expected ^ WARN dangling pointer.
- Passing signal is successful compiletest execution under the selected mode and target filters.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
