# Research: sources/rust/tests/ui/span/issue-24895-copy-clone-dropck.rs

## Purpose
This UI test captures static item semantics, diagnostic span precision, drop-check analysis for `issue-24895-copy-clone-dropck`. The leading source comment states: Check that one cannot subvert Drop Check rule via a user-defined Clone implementation. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 3 functions, 2 impls, 2 statics, 2 structs. Key names: `struct D`, `static str`, `struct S`, `static str`, `impl Clone for S<'a>`, `function clone`, `impl Drop for D<T>`, `function drop`, `function main`. Important attributes/features: `allow(unused_variables, unused_assignments)`. Static items are central data structures; their initializer types, lifetimes, and address/value use are the main compiler inputs.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `clone`, `drop`. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `allow(unused_variables, unused_assignments)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. Its integration point is diagnostic rendering: byte spans, labels, and suggestions must stay aligned with the annotated source. The inline annotations define 1 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Small formatting or parser recovery changes can shift primary spans, labels, or machine-applicable suggestions. Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels. Borrow checker and drop-order refinements can move the reported lifetime boundary or change which value is considered live. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 1 inline expected-diagnostic marker(s), including `^^ ERROR \`d1\` does not live long enough`.
