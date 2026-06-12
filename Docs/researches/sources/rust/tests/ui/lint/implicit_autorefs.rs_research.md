# Research: sources/rust/tests/ui/lint/implicit_autorefs.rs

## Purpose
Exercises rustc lint behavior for `implicit_autorefs` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![allow(dead_code)]
- Lint knobs referenced: lint dead_code
- Declared Rust items include struct Test, struct W, struct Test2, type Target, const Test, const ManuallyDrop, const ManuallyDrop, const w, const i32, const Test2.

## Control Flow
- Compiletest first applies directives such as check-fail, run-rustfix, expected diagnostic: ^ ERROR implicit autoref, expected diagnostic: ^ ERROR implicit autoref, expected diagnostic: ^ ERROR implicit autoref, expected diagnostic: ^ ERROR implicit autoref, expected diagnostic: ^ ERROR implicit autoref, expected diagnostic: ^^ ERROR implicit autoref.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- use std::mem::ManuallyDrop
- use std::ops::Deref
- Depends on rustc lint passes and compiletest expected-output comparison.
- Uses standard library APIs or marker/types visible in the source.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Expected diagnostics include expected ^ ERROR implicit autoref, expected ^ ERROR implicit autoref, expected ^ ERROR implicit autoref, expected ^ ERROR implicit autoref, expected ^ ERROR implicit autoref, expected ^^ ERROR implicit autoref, expected ^ ERROR implicit autoref, expected ^ ERROR implicit autoref.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
