# Research: sources/rust/tests/ui/static/extern-static-normalization-failure-issue-148161.rs

## Purpose
This UI test captures static item semantics, extern item linkage, associated item handling for `extern-static-normalization-failure-issue-148161`. The leading source comment states: Regression test for https://github.com/rust-lang/rust/issues/148161 It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 1 function, 1 impl, 1 static, 1 struct, 1 trait, 2 type aliass. Key names: `trait Trait`, `type alias Assoc`, `impl Trait for u8`, `type alias Assoc`, `struct Struct`, `static VAR`, `function main`. Static items are central data structures; their initializer types, lifetimes, and address/value use are the main compiler inputs.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. The body is compact and exists mainly to trigger type checking, borrow checking, linting, or code generation on the contained expressions. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with const evaluation, item initialization, linkage, and static safety checks. The inline annotations define 1 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 1 inline expected-diagnostic marker(s), including `^ ERROR: the trait bound \`i8: Trait\` is not satisfied`.
