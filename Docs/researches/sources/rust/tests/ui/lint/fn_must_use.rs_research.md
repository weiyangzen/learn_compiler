# Research: sources/rust/tests/ui/lint/fn_must_use.rs

## Purpose
Exercises rustc lint behavior for `fn_must_use` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![warn(unused_must_use)]
- Declared Rust items include struct MyStruct, trait EvenNature, trait Replaceable, trait implementation, trait methods, trait method, trait definition, impl MyStruct, impl EvenNature for MyStruct, impl Replaceable for MyStruct.

## Control Flow
- Compiletest first applies directives such as check-pass, expected diagnostic: ^ WARN attribute cannot be used on trait methods in impl blocks, expected diagnostic: | WARN previously accepted, expected diagnostic: ^ WARN unused return value, expected diagnostic: ^ WARN unused return value.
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

## Test/Build Signals
- Compiletest directives: check-pass.
- Expected diagnostics include expected ^ WARN attribute cannot be used on trait methods in impl blocks, expected | WARN previously accepted, expected WARN unused return value, expected WARN unused return value, expected ^ WARN unused return value, expected ^ WARN unused return value, expected WARN unused return value, expected WARN unused return value.
- Passing signal is successful compiletest execution under the selected mode and target filters.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
