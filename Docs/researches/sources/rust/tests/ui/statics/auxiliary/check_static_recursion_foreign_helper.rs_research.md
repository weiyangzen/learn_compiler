# Research: sources/rust/tests/ui/statics/auxiliary/check_static_recursion_foreign_helper.rs

## Purpose
This UI test captures static item semantics, feature gate handling for `check_static_recursion_foreign_helper`. The leading source comment states: Helper definition for test/run-pass/check-static-recursion-foreign.rs. The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 1 static. Key names: `static test_static`. Important attributes/features: `feature(rustc_private)`. Static items are central data structures; their initializer types, lifetimes, and address/value use are the main compiler inputs.

## Control Flow
There is no runtime control flow; compiler behavior is driven by item declarations, attributes, imports, or parser/type-checker input. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
Explicit dependencies/imports: `use std::ffi::c_int`. Crate-level or lint attributes affect compilation: `feature(rustc_private)`, `crate_name = "check_static_recursion_foreign_helper"`, `crate_type = "lib"`.

## Integration Points
This is an auxiliary crate source intended to be compiled for another UI test via an `aux-build` directive; its exported items form the integration boundary. It integrates with const evaluation, item initialization, linkage, and static safety checks.

## Risks
Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
