# Research: sources/rust/tests/ui/lint/force-warn/warnings-lint-group.rs

## Purpose
Exercises `--force-warn` behavior and its precedence relative to source attributes, lint groups, cap-lints, or default lint levels. This source is a force-warn lint level UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Lint knobs referenced: lint warnings
- Declared Rust items include fn main.

## Control Flow
- Compiletest first applies directives such as compile-flags: --force-warn warnings, expected diagnostic: ? ERROR `warnings` lint group is not supported with ´--force-warn´, expected diagnostic: ? ERROR `warnings` lint group is not supported with ´--force-warn´, expected diagnostic: ? ERROR `warnings` lint group is not supported with ´--force-warn´.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- compile-flags --force-warn warnings
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.

## Test/Build Signals
- Compiletest directives: compile-flags: --force-warn warnings.
- Expected diagnostics include expected ? ERROR `warnings` lint group is not supported with ´--force-warn´, expected ? ERROR `warnings` lint group is not supported with ´--force-warn´, expected ? ERROR `warnings` lint group is not supported with ´--force-warn´.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
