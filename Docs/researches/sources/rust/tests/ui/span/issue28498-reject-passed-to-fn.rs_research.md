# Research: sources/rust/tests/ui/span/issue28498-reject-passed-to-fn.rs

## Purpose
This UI test captures diagnostic span precision, borrow checking, drop-check analysis for `issue28498-reject-passed-to-fn`. The leading source comment states: Demonstrate that a type param in negative position causes dropck to reject code that might indirectly access previously dropped value. Compare with run-pass/issue28498-ugeh-with-passed-to-fn.rs It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 4 functions, 2 impls, 2 structs. Key names: `struct ScribbleOnDrop`, `impl Drop for ScribbleOnDrop`, `function drop`, `struct Foo`, `impl Drop for Foo<T>`, `function drop`, `function callback`, `function main`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `drop`, `drop`, `callback`. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. Its integration point is diagnostic rendering: byte spans, labels, and suggestions must stay aligned with the annotated source. The inline annotations define 1 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Small formatting or parser recovery changes can shift primary spans, labels, or machine-applicable suggestions. Borrow checker and drop-order refinements can move the reported lifetime boundary or change which value is considered live. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 1 inline expected-diagnostic marker(s), including `^ ERROR \`first_dropped\` does not live long enough`.
