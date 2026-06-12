# Research: sources/rust/tests/ui/lint/force-warn/lint-group-allowed-warn-by-default-lint.rs

## Purpose
Exercises `--force-warn` behavior and its precedence relative to source attributes, lint groups, cap-lints, or default lint levels. This source is a force-warn lint level UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![allow(bare_trait_objects)]
- Lint knobs referenced: lint bare_trait_objects
- Declared Rust items include trait SomeTrait, trait objects, fn function, fn main.

## Control Flow
- Compiletest first applies directives such as edition:2015, compile-flags: --force-warn rust-2018-idioms, check-pass, expected diagnostic: ^ WARN trait objects without an explicit `dyn` are deprecated, expected diagnostic: | WARN this is accepted in the current edition.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- compile-flags --force-warn rust-2018-idioms
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.

## Test/Build Signals
- Compiletest directives: compile-flags: --force-warn rust-2018-idioms, check-pass.
- Expected diagnostics include expected ^ WARN trait objects without an explicit `dyn` are deprecated, expected | WARN this is accepted in the current edition.
- Passing signal is successful compiletest execution under the selected mode and target filters.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
