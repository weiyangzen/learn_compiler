# Research: sources/rust/tests/ui/lint/dangling-pointers-from-temporaries/cstring-as-ptr.rs

## Purpose
Exercises dangling pointer diagnostics for addresses or raw pointers derived from temporaries and local values. This source is a dangling pointer lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![deny(temporary_cstring_as_ptr)]
- Lint knobs referenced: lint dangling_pointers_from_temporaries
- Declared Rust items include fn main, macro_rules! mymacro.
- Macro expansion is part of the API surface being linted or used by an auxiliary crate.

## Control Flow
- Compiletest first applies directives such as expected diagnostic: ^ WARNING lint `temporary_cstring_as_ptr` has been renamed to `dangling_pointers_from_temporaries`, expected diagnostic: ^ ERROR dangling pointer, expected diagnostic: ^ ERROR dangling pointer.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- use std::ffi::CString
- Depends on rustc lint passes and compiletest expected-output comparison.
- Uses standard library APIs or marker/types visible in the source.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.

## Test/Build Signals
- Expected diagnostics include expected ^ WARNING lint `temporary_cstring_as_ptr` has been renamed to `dangling_pointers_from_temporaries`, expected ^ ERROR dangling pointer, expected ^ ERROR dangling pointer.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
