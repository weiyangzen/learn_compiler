# Research: sources/rust/tests/ui/span/multiline-span-E0072.rs

## Purpose
This UI test captures diagnostic span precision for `multiline-span-E0072`. The leading source comment states: It should just use the entire body instead of pointing at the next two lines It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 1 function, 1 struct. Key names: `struct ListNode`, `function main`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. The body is compact and exists mainly to trigger type checking, borrow checking, linting, or code generation on the contained expressions. Inline `//~` annotations mark the diagnostic points that the UI harness must match.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. Its integration point is diagnostic rendering: byte spans, labels, and suggestions must stay aligned with the annotated source. The inline annotations define 1 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Small formatting or parser recovery changes can shift primary spans, labels, or machine-applicable suggestions. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 1 inline expected-diagnostic marker(s), including `ERROR has infinite size`.
