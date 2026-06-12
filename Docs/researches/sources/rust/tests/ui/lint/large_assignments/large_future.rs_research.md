# Research: sources/rust/tests/ui/lint/large_assignments/large_future.rs

## Purpose
Exercises rustc lint behavior for `large_future` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![deny(large_assignments)], #![cfg_attr(attribute, feature(large_assignments))], #![cfg_attr(attribute, move_size_limit = "1000")]
- Lint knobs referenced: lint large_assignments
- Declared Rust items include fn main, fn thing.

## Control Flow
- Compiletest first applies directives such as build-fail, only-64bit, revisions: attribute option, [option]compile-flags: -Zmove-size-limit=1000, ignore-parallel-frontend post-monomorphization errors, edition:2018, compile-flags: -Zmir-opt-level=0.
- The same source is compiled under multiple revisions, so `cfg`/`cfg_attr` branches select different attributes or command-line expectations.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- compile-flags -Zmir-opt-level=0
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.
- Revision names are public integration points because they drive `cfg` values and expected stderr/run outcomes.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Feature gates are intentional; stabilizing, renaming, or removing a feature gate changes the expected behavior.

## Test/Build Signals
- Compiletest directives: only-64bit, revisions: attribute option, [option]compile-flags: -Zmove-size-limit=1000, ignore-parallel-frontend post-monomorphization errors, compile-flags: -Zmir-opt-level=0.
- Expected diagnostics include expected ERROR large_assignments, expected ERROR large_assignments.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
