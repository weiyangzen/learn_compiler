# Research: sources/rust/tests/ui/lint/const-item-interior-mutations-const.rs

## Purpose
Exercises rustc lint behavior for `const_item_interior_mutations_const` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![allow(deprecated)], #![allow(dead_code)], #![feature(lock_value_accessors)], #![feature(once_cell_try_insert)], #![feature(once_cell_try)]
- Lint knobs referenced: lint dead_code
- Declared Rust items include const A, const A, const A, const A, const A, const A, fn mutex, fn once, fn rwlock, fn lazy_lock.

## Control Flow
- Compiletest first applies directives such as check-pass, run-rustfix, expected diagnostic: ^ WARN mutation of an interior mutable `const` item with call to `set`, expected diagnostic: ^ WARN mutation of an interior mutable `const` item with call to `replace`, expected diagnostic: ^ WARN mutation of an interior mutable `const` item with call to `lock`, expected diagnostic: ^ WARN mutation of an interior mutable `const` item with call to `try_lock`, expected diagnostic: ^ WARN mutation of an interior mutable `const` item with call to `clear_poison`, expected diagnostic: ^ WARN mutation of an interior mutable `const` item with call to `call_once`.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- use std::sync::{Condvar, LazyLock, Mutex, Once, OnceLock, RwLock}
- use std::time::Duration
- Depends on rustc lint passes and compiletest expected-output comparison.
- Uses standard library APIs or marker/types visible in the source.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Feature gates are intentional; stabilizing, renaming, or removing a feature gate changes the expected behavior.

## Test/Build Signals
- Compiletest directives: check-pass.
- Expected diagnostics include expected ^ WARN mutation of an interior mutable `const` item with call to `set`, expected ^ WARN mutation of an interior mutable `const` item with call to `replace`, expected ^ WARN mutation of an interior mutable `const` item with call to `lock`, expected ^ WARN mutation of an interior mutable `const` item with call to `try_lock`, expected ^ WARN mutation of an interior mutable `const` item with call to `clear_poison`, expected ^ WARN mutation of an interior mutable `const` item with call to `call_once`, expected ^ WARN mutation of an interior mutable `const` item with call to `call_once_force`, expected ^ WARN mutation of an interior mutable `const` item with call to `wait`.
- Passing signal is successful compiletest execution under the selected mode and target filters.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
