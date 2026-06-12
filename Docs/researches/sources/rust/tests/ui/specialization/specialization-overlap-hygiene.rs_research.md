# Research: sources/rust/tests/ui/specialization/specialization-overlap-hygiene.rs

## Purpose
This UI test captures specialization/default impl selection, macro expansion spans, impl overlap detection for `specialization-overlap-hygiene`. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 5 functions, 3 impls, 1 macro, 1 struct. Key names: `struct X`, `macro define_f_legacy`, `function f`, `function g`, `impl X`, `function f`, `function g`, `impl X`, `impl X`, `function main`. Important attributes/features: `feature(decl_macro)`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `f`, `g`, `f`, `g`. Macro expansion is part of the control path, with diagnostics expected to preserve either call-site or definition-site spans as written. Inline `//~` annotations mark the diagnostic points that the UI harness must match.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `feature(decl_macro)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with trait selection, coherence, associated item normalization, and feature-gate paths for specialization. The inline annotations define 1 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Trait solver or coherence changes can alter which impl is selected or whether an overlap is accepted. Macro hygiene or expansion span changes can alter whether diagnostics point at the macro definition or invocation. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 1 inline expected-diagnostic marker(s), including `ERROR duplicate definitions with name \`f\``. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
