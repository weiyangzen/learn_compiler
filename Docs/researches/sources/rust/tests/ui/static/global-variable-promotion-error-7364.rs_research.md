# Research: sources/rust/tests/ui/static/global-variable-promotion-error-7364.rs

## Purpose
This UI test captures static item semantics, const evaluation and const contexts, associated item handling for `global-variable-promotion-error-7364`. The leading source comment states: https://github.com/rust-lang/rust/issues/7364 It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 1 function, 1 static. Key names: `static boxed`, `function main`. Static items are central data structures; their initializer types, lifetimes, and address/value use are the main compiler inputs.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. The body is compact and exists mainly to trigger type checking, borrow checking, linting, or code generation on the contained expressions. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
Explicit dependencies/imports: `use std::cell::RefCell`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with const evaluation, item initialization, linkage, and static safety checks. The inline annotations define 2 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 2 inline expected-diagnostic marker(s), including `^ ERROR \`RefCell<isize>\` cannot be shared between threads safely [E0277]`, `| ERROR cannot call non-const associated function`.
