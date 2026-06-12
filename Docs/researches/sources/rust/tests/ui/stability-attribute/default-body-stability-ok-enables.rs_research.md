# Research: sources/rust/tests/ui/stability-attribute/default-body-stability-ok-enables.rs

## Purpose
This UI test captures default item behavior, stability attribute checking, extern item linkage for `default-body-stability-ok-enables`. The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 1 function, 2 impls, 1 struct. Key names: `struct Type`, `impl JustTrait for Type`, `impl Equal for Type`, `function neq`. Important attributes/features: `feature(fun_default_body, eq_default_body, constant_default_body)`.

## Control Flow
There is no conventional `main`; control flow is represented by item bodies such as `neq`. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
Explicit dependencies/imports: `extern crate default_body`, `use default_body::{Equal, JustTrait}`. Crate-level or lint attributes affect compilation: `crate_type = "lib"`, `feature(fun_default_body, eq_default_body, constant_default_body)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with staged API stability checking, feature implication logic, and unstable-use diagnostics. The expected contract is successful checking/building without requiring runtime behavior.

## Risks
Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
