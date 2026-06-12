# Research: sources/rust/tests/ui/static/duplicated-fields-issue-125842.rs

## Purpose
This UI test captures static item semantics for `duplicated-fields-issue-125842`. The leading source comment states: Do not try to evaluate static initalizers that reference ill-defined types. This used to be an ICE. See issues #125842 and #124464. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 1 function, 2 statics, 1 struct. Key names: `struct Struct`, `static STATIC_A`, `static STATIC_B`, `function main`. Static items are central data structures; their initializer types, lifetimes, and address/value use are the main compiler inputs.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. The body is compact and exists mainly to trigger type checking, borrow checking, linting, or code generation on the contained expressions. Inline `//~` annotations mark the diagnostic points that the UI harness must match.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with const evaluation, item initialization, linkage, and static safety checks. The inline annotations define 1 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 1 inline expected-diagnostic marker(s), including `^ ERROR field \`field\` is already declared`.
