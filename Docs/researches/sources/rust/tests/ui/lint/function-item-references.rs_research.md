# Research: sources/rust/tests/ui/lint/function-item-references.rs

## Purpose
Exercises rustc lint behavior for `function_item_references` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![feature(c_variadic)], #![warn(function_item_references)]
- Lint knobs referenced: lint function_item_references
- Linkage/FFI attributes and extern surfaces: extern ABI C, extern ABI C, extern ABI C
- Declared Rust items include trait HasItem, type Item, type bound, const N, const N, const M, const _, const _, const _, fn nop.

## Control Flow
- Compiletest first applies directives such as check-pass, expected diagnostic: ^ WARNING taking a reference to a function item does not give a function pointer, expected diagnostic: ^ WARNING taking a reference to a function item does not give a function pointer, expected diagnostic: ^ WARNING taking a reference to a function item does not give a function pointer, expected diagnostic: ^ WARNING taking a reference to a function item does not give a function pointer, expected diagnostic: ^ WARNING taking a reference to a function item does not give a function pointer, expected diagnostic: ^ WARNING taking a reference to a function item does not give a function pointer, expected diagnostic: ^ WARNING taking a reference to a function item does not give a function pointer.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- use std::fmt::Pointer
- use std::fmt::Formatter
- Depends on rustc lint passes and compiletest expected-output comparison.
- Uses standard library APIs or marker/types visible in the source.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Feature gates are intentional; stabilizing, renaming, or removing a feature gate changes the expected behavior.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: check-pass.
- Expected diagnostics include expected ^ WARNING taking a reference to a function item does not give a function pointer, expected ^ WARNING taking a reference to a function item does not give a function pointer, expected ^ WARNING taking a reference to a function item does not give a function pointer, expected ^ WARNING taking a reference to a function item does not give a function pointer, expected ^ WARNING taking a reference to a function item does not give a function pointer, expected ^ WARNING taking a reference to a function item does not give a function pointer, expected ^ WARNING taking a reference to a function item does not give a function pointer, expected ^ WARNING taking a reference to a function item does not give a function pointer.
- Passing signal is successful compiletest execution under the selected mode and target filters.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
