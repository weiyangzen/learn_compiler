# Research: sources/rust/tests/ui/span/mut-arg-hint.rs

## Purpose
This UI test captures diagnostic span precision, borrow checking, trait solving for `mut-arg-hint`. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 4 functions, 1 impl, 1 struct, 1 trait. Key names: `trait B`, `function foo`, `function foo`, `struct A`, `impl A`, `function foo`, `function main`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `foo`, `foo`, `foo`. Inline `//~` annotations mark the diagnostic points that the UI harness must match.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. Its integration point is diagnostic rendering: byte spans, labels, and suggestions must stay aligned with the annotated source. The inline annotations define 3 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Small formatting or parser recovery changes can shift primary spans, labels, or machine-applicable suggestions. Borrow checker and drop-order refinements can move the reported lifetime boundary or change which value is considered live. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 3 inline expected-diagnostic marker(s), including `ERROR cannot borrow \`*a\` as mutable, as it is behind a \`&\` reference`, `ERROR cannot borrow \`*a\` as mutable, as it is behind a \`&\` reference`, `ERROR cannot borrow \`*a\` as mutable, as it is behind a \`&\` reference`.
