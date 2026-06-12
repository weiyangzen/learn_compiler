# Research: sources/rust/tests/ui/span/macro-span-caller-replacement.rs

## Purpose
This UI test captures diagnostic span precision, macro expansion spans for `macro-span-caller-replacement`. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 2 functions, 1 macro. Key names: `macro macro_with_format`, `function check_5`, `function main`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `check_5`. Macro expansion is part of the control path, with diagnostics expected to preserve either call-site or definition-site spans as written. Inline `//~` annotations mark the diagnostic points that the UI harness must match.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. Its integration point is diagnostic rendering: byte spans, labels, and suggestions must stay aligned with the annotated source. The inline annotations define 2 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Small formatting or parser recovery changes can shift primary spans, labels, or machine-applicable suggestions. Macro hygiene or expansion span changes can alter whether diagnostics point at the macro definition or invocation. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 2 inline expected-diagnostic marker(s), including `ERROR mismatched types`, `ERROR mismatched types`.
