# Research: sources/rust/tests/ui/lint/force-warn/allowed-cli-deny-by-default-lint.rs

## Purpose
Exercises `--force-warn` behavior and its precedence relative to source attributes, lint groups, cap-lints, or default lint levels. This source is a force-warn lint level UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Declared Rust items include fn main.

## Control Flow
- Compiletest first applies directives such as compile-flags: -A mutable_transmutes --force-warn mutable_transmutes, check-pass.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- compile-flags -A mutable_transmutes --force-warn mutable_transmutes
- Depends on rustc lint passes and compiletest expected-output comparison.
- Uses standard library APIs or marker/types visible in the source.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: compile-flags: -A mutable_transmutes --force-warn mutable_transmutes, check-pass.
- Expected diagnostics include expected WARN: undefined behavior.
- Passing signal is successful compiletest execution under the selected mode and target filters.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
