# Research: sources/rust/tests/ui/span/wf-method-late-bound-regions.rs

## Purpose
This UI test captures diagnostic span precision, region inference, trait solving for `wf-method-late-bound-regions`. The leading source comment states: A method's receiver must be well-formed, even if it has late-bound regions. Because of this, a method's substs being well-formed does not imply that the method's implied bounds are met. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 3 functions, 1 impl, 1 struct, 1 trait. Key names: `struct Foo`, `trait Bar`, `function xmute`, `impl Bar<'b> for Foo<'b>`, `function xmute`, `function main`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `xmute`, `xmute`. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. Its integration point is diagnostic rendering: byte spans, labels, and suggestions must stay aligned with the annotated source. The inline annotations define 1 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Small formatting or parser recovery changes can shift primary spans, labels, or machine-applicable suggestions. Borrow checker and drop-order refinements can move the reported lifetime boundary or change which value is considered live. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 1 inline expected-diagnostic marker(s), including `^^ ERROR \`pointer\` does not live long enough`.
