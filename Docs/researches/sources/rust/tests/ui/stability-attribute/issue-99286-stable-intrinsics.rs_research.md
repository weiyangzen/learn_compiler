# Research: sources/rust/tests/ui/stability-attribute/issue-99286-stable-intrinsics.rs

## Purpose
This UI test captures stability attribute checking, unstable feature gating, stable API exposure for `issue-99286-stable-intrinsics`. The leading source comment states: Regression test for issue #99286 Tests that stabilized intrinsics are accessible through 'std::intrinsics', even though the module The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 1 function. Key names: `function main`. Important attributes/features: `allow(unused_imports)`, `allow(deprecated)`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. The body is compact and exists mainly to trigger type checking, borrow checking, linting, or code generation on the contained expressions. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
Explicit dependencies/imports: `use std::intrinsics::copy_nonoverlapping as _`, `use std::intrinsics::copy as _`, `use std::intrinsics::write_bytes as _`, `use std::intrinsics::{copy_nonoverlapping, copy, write_bytes}`. Crate-level or lint attributes affect compilation: `allow(unused_imports)`, `allow(deprecated)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with staged API stability checking, feature implication logic, and unstable-use diagnostics. The expected contract is successful checking/building without requiring runtime behavior.

## Risks
Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults.
