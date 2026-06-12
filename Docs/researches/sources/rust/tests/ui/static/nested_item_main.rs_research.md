# Research: sources/rust/tests/ui/static/nested_item_main.rs

## Purpose
This UI test captures static item semantics, extern item linkage for `nested_item_main`. The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 1 function. Key names: `function main`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. The body is compact and exists mainly to trigger type checking, borrow checking, linting, or code generation on the contained expressions.

## Dependencies
Explicit dependencies/imports: `extern crate nested_item`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with const evaluation, item initialization, linkage, and static safety checks. The expected contract is successful compilation and execution under compiletest.

## Risks
Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults.
