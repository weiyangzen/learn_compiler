# Research: sources/rust/tests/ui/span/issue-23338-locals-die-before-temps-of-body.rs

## Purpose
This UI test captures diagnostic span precision, borrow checking, where-clause obligations for `issue-23338-locals-die-before-temps-of-body`. The leading source comment states: This is just checking that we still reject code where temp values are borrowing values for longer than they will be around. Compare to run-pass/issue-23338-params-outlive-temps-of-body.rs It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 3 functions. Key names: `function foo`, `function foo2`, `function main`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `foo`, `foo2`. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
Explicit dependencies/imports: `use std::cell::RefCell`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. Its integration point is diagnostic rendering: byte spans, labels, and suggestions must stay aligned with the annotated source. The inline annotations define 2 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Small formatting or parser recovery changes can shift primary spans, labels, or machine-applicable suggestions. Borrow checker and drop-order refinements can move the reported lifetime boundary or change which value is considered live. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 2 inline expected-diagnostic marker(s), including `^^ ERROR \`y\` does not live long enough`, `^^ ERROR \`y\` does not live long enough`.
