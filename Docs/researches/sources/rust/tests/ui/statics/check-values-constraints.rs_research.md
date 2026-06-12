# Research: sources/rust/tests/ui/statics/check-values-constraints.rs

## Purpose
This UI test captures mutable static safety, static item semantics, drop order and destructors for `check-values-constraints`. The leading source comment states: Verifies all possible restrictions for statics values. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 2 enums, 4 functions, 3 impls, 21 statics, 4 structs. Key names: `struct WithDtor`, `impl Drop for WithDtor`, `function drop`, `enum SafeEnum`, `static STATIC1`, `static STATIC2`, `static STATIC3`, `enum UnsafeEnum`, `impl Drop for UnsafeEnum`, `function drop`, `static STATIC4`, `static STATIC5`, `struct SafeStruct`, `static STATIC6`, and 20 more. Important attributes/features: `allow(warnings)`. Mutable statics are central data structures, and accesses are expected to require unsafe context or specific raw-reference handling.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `drop`, `drop`, `drop`. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
Explicit dependencies/imports: `use std::marker`. Crate-level or lint attributes affect compilation: `allow(warnings)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with const evaluation, item initialization, linkage, and static safety checks. The inline annotations define 17 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels. Borrow checker and drop-order refinements can move the reported lifetime boundary or change which value is considered live. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 17 inline expected-diagnostic marker(s), including `^ ERROR destructor of`, `^ ERROR cannot call non-const function`, `| ERROR cannot call non-const`, `ERROR cannot call non-const method`, `ERROR cannot call non-const function`, `| ERROR cannot call non-const`, ...
