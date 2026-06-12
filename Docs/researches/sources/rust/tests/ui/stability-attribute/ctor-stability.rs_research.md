# Research: sources/rust/tests/ui/stability-attribute/ctor-stability.rs

## Purpose
This UI test captures stability attribute checking, extern item linkage for `ctor-stability`. The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 1 function. Key names: `function main`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. The body is compact and exists mainly to trigger type checking, borrow checking, linting, or code generation on the contained expressions.

## Dependencies
Explicit dependencies/imports: `extern crate ctor_stability`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with staged API stability checking, feature implication logic, and unstable-use diagnostics. The expected contract is successful checking/building without requiring runtime behavior.

## Risks
Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults.
