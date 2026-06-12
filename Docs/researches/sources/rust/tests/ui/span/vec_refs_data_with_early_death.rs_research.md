# Research: sources/rust/tests/ui/span/vec_refs_data_with_early_death.rs

## Purpose
This UI test captures diagnostic span precision, borrow checking, drop-check analysis for `vec_refs_data_with_early_death`. The leading source comment states: This test is a simple example of code that violates the dropck rules: it pushes `&x` and `&y` into a bag (with dtor), but the referenced data will be dropped before the bag is. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 4 functions, 2 impls, 1 struct. Key names: `function main`, `struct Bag`, `impl Drop for Bag<T>`, `function drop`, `impl Bag<T>`, `function new`, `function push`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `drop`, `new`, `push`. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. Its integration point is diagnostic rendering: byte spans, labels, and suggestions must stay aligned with the annotated source. The inline annotations define 2 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Small formatting or parser recovery changes can shift primary spans, labels, or machine-applicable suggestions. Borrow checker and drop-order refinements can move the reported lifetime boundary or change which value is considered live. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 2 inline expected-diagnostic marker(s), including `^ ERROR \`x\` does not live long enough`, `^ ERROR \`y\` does not live long enough`.
