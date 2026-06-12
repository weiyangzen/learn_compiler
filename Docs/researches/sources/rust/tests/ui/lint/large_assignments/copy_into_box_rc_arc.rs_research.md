# Research: sources/rust/tests/ui/lint/large_assignments/copy_into_box_rc_arc.rs

## Purpose
Exercises rustc lint behavior for `copy_into_box_rc_arc` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![deny(large_assignments)], #![feature(large_assignments)], #![move_size_limit = "1000"]
- Lint knobs referenced: lint large_assignments
- Declared Rust items include struct NotBox, impl NotBox, fn main, fn new.

## Control Flow
- Compiletest first applies directives such as build-fail, only-64bit, ignore-parallel-frontend post-monomorphization errors, edition:2018, compile-flags: -Zmir-opt-level=1.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- use std::{sync::Arc, rc::Rc}
- compile-flags -Zmir-opt-level=1
- Depends on rustc lint passes and compiletest expected-output comparison.
- Uses standard library APIs or marker/types visible in the source.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Feature gates are intentional; stabilizing, renaming, or removing a feature gate changes the expected behavior.

## Test/Build Signals
- Compiletest directives: only-64bit, ignore-parallel-frontend post-monomorphization errors, compile-flags: -Zmir-opt-level=1.
- Expected diagnostics include expected ERROR large_assignments, expected ERROR large_assignments.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
