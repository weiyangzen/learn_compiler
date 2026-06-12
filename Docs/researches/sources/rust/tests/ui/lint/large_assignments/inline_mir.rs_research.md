# Research: sources/rust/tests/ui/lint/large_assignments/inline_mir.rs

## Purpose
Exercises rustc lint behavior for `inline_mir` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![feature(large_assignments)], #![deny(large_assignments)], #![move_size_limit = "1000"]
- Lint knobs referenced: lint large_assignments
- Declared Rust items include fn main.

## Control Flow
- Compiletest first applies directives such as ignore-parallel-frontend post-monomorphization errors, build-fail, compile-flags: -Zmir-opt-level=1 -Zinline-mir.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- compile-flags -Zmir-opt-level=1 -Zinline-mir
- Depends on rustc lint passes and compiletest expected-output comparison.
- Uses standard library APIs or marker/types visible in the source.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Feature gates are intentional; stabilizing, renaming, or removing a feature gate changes the expected behavior.

## Test/Build Signals
- Compiletest directives: ignore-parallel-frontend post-monomorphization errors, compile-flags: -Zmir-opt-level=1 -Zinline-mir.
- Expected diagnostics include expected ERROR large_assignments, expected ERROR large_assignments.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
