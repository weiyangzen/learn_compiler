# Research: sources/rust/tests/ui/statics/check-recursion-foreign.rs

## Purpose
This UI test captures static item semantics, extern item linkage for `check-recursion-foreign`. The leading source comment states: Static recursion check shouldn't fail when given a foreign item (#18279) The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 1 function, 3 statics. Key names: `static test_static`, `static B`, `static c_int`, `function main`. Static items are central data structures; their initializer types, lifetimes, and address/value use are the main compiler inputs.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. The body is compact and exists mainly to trigger type checking, borrow checking, linting, or code generation on the contained expressions.

## Dependencies
Explicit dependencies/imports: `extern crate check_static_recursion_foreign_helper`, `use std::ffi::c_int`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with const evaluation, item initialization, linkage, and static safety checks. The expected contract is successful compilation and execution under compiletest.

## Risks
Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults.
