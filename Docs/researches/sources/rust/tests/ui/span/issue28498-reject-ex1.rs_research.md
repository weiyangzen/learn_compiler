# Research: sources/rust/tests/ui/span/issue28498-reject-ex1.rs

## Purpose
This UI test captures specialization/default impl selection, diagnostic span precision, borrow checking for `issue28498-reject-ex1`. The leading source comment states: Example taken from RFC 1238 text https://github.com/rust-lang/rfcs/blob/master/text/1238-nonparametric-dropck.md #examples-of-code-that-will-start-to-be-rejected It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 3 functions, 1 impl, 2 structs. Key names: `struct Concrete`, `struct Foo`, `function potentially_specialized_wrt_t`, `impl Drop for Foo<T>`, `function drop`, `function main`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `potentially_specialized_wrt_t`, `drop`. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
Explicit dependencies/imports: `use std::cell::Cell`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. Its integration point is diagnostic rendering: byte spans, labels, and suggestions must stay aligned with the annotated source. The inline annotations define 1 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Small formatting or parser recovery changes can shift primary spans, labels, or machine-applicable suggestions. Trait solver or coherence changes can alter which impl is selected or whether an overlap is accepted. Borrow checker and drop-order refinements can move the reported lifetime boundary or change which value is considered live. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 1 inline expected-diagnostic marker(s), including `^ ERROR borrow may still be in use when destructor runs`.
