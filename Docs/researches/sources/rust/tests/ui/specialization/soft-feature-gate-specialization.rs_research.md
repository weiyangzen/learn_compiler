# Research: sources/rust/tests/ui/specialization/soft-feature-gate-specialization.rs

## Purpose
This UI test captures specialization/default impl selection, min_specialization feature restrictions, default item behavior for `soft-feature-gate-specialization`. The leading source comment states: For historical reasons, item modifier `default` doesn't have a proper pre-expansion feature gate. We're now at least issuing a warning for those that only exist before macro expansion. FIXME(#154045): Turn this pre-expansion warning into an error and remove the post-expansion gate. The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 1 const, 3 functions, 2 impls, 1 type alias. Key names: `impl Trait for ()`, `type alias Ty`, `const CT`, `function fn_`, `function fn_`, `impl Trait for ()`, `function main`. The source uses specialization syntax such as `default impl` or default trait items, so the important semantic unit is the relationship between a blanket implementation and a more specific implementation.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `fn_`, `fn_`. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with trait selection, coherence, associated item normalization, and feature-gate paths for specialization. The expected contract is successful checking/building without requiring runtime behavior.

## Risks
Trait solver or coherence changes can alter which impl is selected or whether an overlap is accepted. Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax. Macro hygiene or expansion span changes can alter whether diagnostics point at the macro definition or invocation.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults.
