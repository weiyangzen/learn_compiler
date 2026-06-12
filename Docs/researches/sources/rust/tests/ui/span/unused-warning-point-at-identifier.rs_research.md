# Research: sources/rust/tests/ui/span/unused-warning-point-at-identifier.rs

## Purpose
This UI test captures diagnostic span precision, const evaluation and const contexts for `unused-warning-point-at-identifier`. It is primarily an expected-diagnostic test with inline annotations.

## Important APIs/Data Structures
Declared Rust items include 1 enum, 3 functions, 1 struct. Key names: `enum Enum`, `struct Struct`, `function func`, `function func_complete_span`, `function main`. Important attributes/features: `warn(unused)`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `func`, `func_complete_span`. Inline `//~` annotations mark the diagnostic points that the UI harness must match.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `warn(unused)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. Its integration point is diagnostic rendering: byte spans, labels, and suggestions must stay aligned with the annotated source. The inline annotations define 4 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Small formatting or parser recovery changes can shift primary spans, labels, or machine-applicable suggestions. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 4 inline expected-diagnostic marker(s), including `WARN enum \`Enum\` is never used`, `WARN struct \`Struct\` is never constructed`, `WARN function \`func\` is never used`, `WARN function \`func_complete_span\` is never used`.
