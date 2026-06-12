# Research: sources/rust/tests/ui/specialization/min_specialization/allow_internal_unstable.rs

## Purpose
This UI test captures specialization/default impl selection, min_specialization feature restrictions, unstable feature gating for `allow_internal_unstable`. The leading source comment states: test for #119950 The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 1 function, 3 impls, 1 macro, 1 struct, 1 trait. Key names: `macro test`, `struct T`, `trait Tr`, `impl Tr for T<U>`, `impl Tr for T<u8>`, `impl specialization_trait::SpecTrait for T<U>`, `function method`. Important attributes/features: `allow(internal_features)`, `feature(allow_internal_unstable)`, `allow_internal_unstable(min_specialization)`.

## Control Flow
There is no conventional `main`; control flow is represented by item bodies such as `method`. Macro expansion is part of the control path, with diagnostics expected to preserve either call-site or definition-site spans as written. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
Explicit dependencies/imports: `extern crate specialization_trait`. Crate-level or lint attributes affect compilation: `allow(internal_features)`, `feature(allow_internal_unstable)`, `allow_internal_unstable(min_specialization)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with trait selection, coherence, associated item normalization, and feature-gate paths for specialization. The expected contract is successful checking/building without requiring runtime behavior.

## Risks
Trait solver or coherence changes can alter which impl is selected or whether an overlap is accepted. Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax. Macro hygiene or expansion span changes can alter whether diagnostics point at the macro definition or invocation.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
