# Research: sources/rust/tests/ui/static/static-list-initialization-5917.rs

## Purpose
This UI test captures static item semantics for `static-list-initialization-5917`. The leading source comment states: https://github.com/rust-lang/rust/issues/5917 The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 1 function, 1 static, 1 struct. Key names: `struct T`, `static t`, `function main`. Important attributes/features: `allow(non_upper_case_globals)`. Static items are central data structures; their initializer types, lifetimes, and address/value use are the main compiler inputs.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. The body is compact and exists mainly to trigger type checking, borrow checking, linting, or code generation on the contained expressions.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `allow(non_upper_case_globals)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with const evaluation, item initialization, linkage, and static safety checks. The expected contract is successful compilation and execution under compiletest.

## Risks
Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults.
