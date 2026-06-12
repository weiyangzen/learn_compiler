# Research: sources/rust/tests/ui/specialization/min_specialization/specialization_marker.rs

## Purpose
This UI test captures specialization/default impl selection, min_specialization feature restrictions, trait solving for `specialization_marker`. The leading source comment states: Test that `rustc_unsafe_specialization_marker` is only allowed on marker traits. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 2 functions, 2 traits, 1 type alias. Key names: `trait SpecMarker`, `function f`, `trait SpecMarker2`, `type alias X`, `function main`. Important attributes/features: `feature(rustc_attrs)`, `rustc_unsafe_specialization_marker`, `rustc_unsafe_specialization_marker`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `f`. Inline `//~` annotations mark the diagnostic points that the UI harness must match.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `feature(rustc_attrs)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with trait selection, coherence, associated item normalization, and feature-gate paths for specialization. The inline annotations define 2 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Trait solver or coherence changes can alter which impl is selected or whether an overlap is accepted. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 2 inline expected-diagnostic marker(s), including `^ ERROR marker traits`, `^ ERROR marker traits`. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
