# Research: sources/rust/tests/ui/static/raw-ref-static-mut.rs

## Purpose
This UI test captures mutable static safety, static item semantics, const evaluation and const contexts for `raw-ref-static-mut`. The leading source comment states: see https://github.com/rust-lang/rust/issues/125833 notionally, taking the address of a static mut is a safe operation, as we only point at it instead of generating a true reference to it The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 1 const, 1 function, 1 static. Key names: `static NOWHERE`, `function main`, `const NOWHERE`. Mutable statics are central data structures, and accesses are expected to require unsafe context or specific raw-reference handling.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. The body is compact and exists mainly to trigger type checking, borrow checking, linting, or code generation on the contained expressions.

## Dependencies
Explicit dependencies/imports: `use std::ptr`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with const evaluation, item initialization, linkage, and static safety checks. The expected contract is successful checking/building without requiring runtime behavior.

## Risks
Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults.
