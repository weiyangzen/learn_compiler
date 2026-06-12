# Research: sources/rust/tests/ui/lint/bare-trait-objects-path.rs

## Purpose
Exercises rustc lint behavior for `bare_trait_objects_path` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![feature(associated_type_defaults)]
- Declared Rust items include trait Assoc, trait Dyn, trait objects, trait objects, trait objects, trait objects, impl Assoc for dyn Dyn, type Ty, const CONST, fn func.

## Control Flow
- Compiletest first applies directives such as edition: 2015, expected diagnostic: ^ WARN trait objects without an explicit `dyn` are deprecated, expected diagnostic: | WARN this is accepted in the current edition, expected diagnostic: ^ WARN trait objects without an explicit `dyn` are deprecated, expected diagnostic: | WARN this is accepted in the current edition, expected diagnostic: ^ WARN trait objects without an explicit `dyn` are deprecated, expected diagnostic: | WARN this is accepted in the current edition, expected diagnostic: ^ WARN trait objects without an explicit `dyn` are deprecated.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Feature gates are intentional; stabilizing, renaming, or removing a feature gate changes the expected behavior.

## Test/Build Signals
- Expected diagnostics include expected ^ WARN trait objects without an explicit `dyn` are deprecated, expected | WARN this is accepted in the current edition, expected ^ WARN trait objects without an explicit `dyn` are deprecated, expected | WARN this is accepted in the current edition, expected ^ WARN trait objects without an explicit `dyn` are deprecated, expected | WARN this is accepted in the current edition, expected ERROR ambiguous associated type, expected ^ WARN trait objects without an explicit `dyn` are deprecated.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
