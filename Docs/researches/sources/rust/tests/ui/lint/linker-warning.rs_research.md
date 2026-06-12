# Research: sources/rust/tests/ui/lint/linker-warning.rs

## Purpose
Exercises rustc lint behavior for `linker_warning` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![crate_type = "lib"], #![warn(unused_attributes)], #![allow(linker_messages)]
- Lint knobs referenced: lint linker_messages
- Declared Rust items include fn foo.

## Control Flow
- Compiletest first applies directives such as check-pass, expected diagnostic: ^ WARNING unused attribute, expected diagnostic: ^ WARNING should be an inner attribute.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate is library-like or auxiliary; compiletest consumes its declarations from another test or checks diagnostics during compilation.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.
- The test is sensitive to how rustc translates attributes or `-C` options into native linker arguments.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.

## Test/Build Signals
- Compiletest directives: check-pass.
- Expected diagnostics include expected ^ WARNING unused attribute, expected ^ WARNING should be an inner attribute.
- Passing signal is successful compiletest execution under the selected mode and target filters.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
