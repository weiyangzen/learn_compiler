# Research: sources/rust/tests/ui/static/raw-ref-extern-static.rs

## Purpose
This UI test captures mutable static safety, static item semantics, extern item linkage for `raw-ref-extern-static`. The leading source comment states: see https://github.com/rust-lang/rust/issues/125833 notionally, taking the address of an extern static is a safe operation, as we only point at it instead of generating a true reference to it The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 2 consts, 1 function, 2 statics. Key names: `static THERE`, `static SOMEWHERE`, `function main`, `const THERE`, `const SOMEWHERE`. Mutable statics are central data structures, and accesses are expected to require unsafe context or specific raw-reference handling.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. The body is compact and exists mainly to trigger type checking, borrow checking, linting, or code generation on the contained expressions. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
Explicit dependencies/imports: `use std::ptr`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with const evaluation, item initialization, linkage, and static safety checks. The expected contract is successful checking/building without requiring runtime behavior.

## Risks
Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults.
