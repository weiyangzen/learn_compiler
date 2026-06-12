# Research: sources/rust/tests/ui/span/vec-must-not-hide-type-from-dropck.rs

## Purpose
This UI test captures static item semantics, diagnostic span precision, lifetime and region checking for `vec-must-not-hide-type-from-dropck`. The leading source comment states: Checking that `Vec<T>` cannot hide lifetimes within `T` when `T` implements `Drop` and might access methods of values that have since been deallocated. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 11 functions, 5 impls, 2 mods, 1 static, 3 structs, 1 trait. Key names: `mod s`, `static S_COUNT`, `function next_count`, `mod id`, `struct Id`, `impl Id`, `function new`, `function count`, `impl Drop for Id`, `function drop`, `trait HasId`, `function count`, `struct CheckId`, `function CheckId`, and 9 more. Important attributes/features: `allow(non_snake_case)`. Static items are central data structures; their initializer types, lifetimes, and address/value use are the main compiler inputs.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `next_count`, `new`, `count`, `drop`, `count`, `CheckId`, `drop`, `count`. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
Explicit dependencies/imports: `use std::cell::Cell`, `use id::Id`, `use std::sync::atomic::{AtomicUsize, Ordering}`, `use crate::s`. Crate-level or lint attributes affect compilation: `allow(non_snake_case)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. Its integration point is diagnostic rendering: byte spans, labels, and suggestions must stay aligned with the annotated source. The inline annotations define 2 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Small formatting or parser recovery changes can shift primary spans, labels, or machine-applicable suggestions. Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels. Borrow checker and drop-order refinements can move the reported lifetime boundary or change which value is considered live. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 2 inline expected-diagnostic marker(s), including `^ ERROR \`c2\` does not live long enough`, `^ ERROR \`c1\` does not live long enough`.
