# Research: sources/rust/tests/ui/span/macro-ty-params.rs

## Purpose
This UI test captures default item behavior, diagnostic span precision, macro expansion spans for `macro-ty-params`. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 1 function, 2 macros, 1 struct. Key names: `macro m`, `struct U`, `macro foo`, `function main`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. The body is compact and exists mainly to trigger type checking, borrow checking, linting, or code generation on the contained expressions. Macro expansion is part of the control path, with diagnostics expected to preserve either call-site or definition-site spans as written. Inline `//~` annotations mark the diagnostic points that the UI harness must match.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. Its integration point is diagnostic rendering: byte spans, labels, and suggestions must stay aligned with the annotated source. The inline annotations define 3 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Small formatting or parser recovery changes can shift primary spans, labels, or machine-applicable suggestions. Macro hygiene or expansion span changes can alter whether diagnostics point at the macro definition or invocation. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 3 inline expected-diagnostic marker(s), including `ERROR generic arguments in macro path`, `ERROR generic arguments in macro path`, `^ ERROR unexpected generic arguments in path`.
