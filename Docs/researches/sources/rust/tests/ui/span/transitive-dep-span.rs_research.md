# Research: sources/rust/tests/ui/span/transitive-dep-span.rs

## Purpose
This UI test captures extern item linkage, diagnostic span precision, macro expansion spans for `transitive-dep-span`. The leading source comment states: Tests that we properly serialize/deserialize spans from transitive dependencies (e.g. imported SourceFiles) The order of these next lines is important, since we need It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 1 function. Key names: `function main`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. The body is compact and exists mainly to trigger type checking, borrow checking, linting, or code generation on the contained expressions. Inline `//~` annotations mark the diagnostic points that the UI harness must match.

## Dependencies
Explicit dependencies/imports: `extern crate transitive_dep_two`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. Its integration point is diagnostic rendering: byte spans, labels, and suggestions must stay aligned with the annotated source. The inline annotations define 1 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Small formatting or parser recovery changes can shift primary spans, labels, or machine-applicable suggestions. Macro hygiene or expansion span changes can alter whether diagnostics point at the macro definition or invocation. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 1 inline expected-diagnostic marker(s), including `ERROR expected one of`.
