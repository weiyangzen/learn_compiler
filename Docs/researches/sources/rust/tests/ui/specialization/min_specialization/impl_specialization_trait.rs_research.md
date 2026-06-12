# Research: sources/rust/tests/ui/specialization/min_specialization/impl_specialization_trait.rs

## Purpose
This UI test captures specialization/default impl selection, min_specialization feature restrictions, unstable feature gating for `impl_specialization_trait`. The leading source comment states: Check that specialization traits can't be implemented without a feature. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 2 functions, 1 impl, 1 struct. Key names: `struct A`, `impl specialization_trait::SpecTrait for A`, `function method`, `function main`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `method`. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
Explicit dependencies/imports: `extern crate specialization_trait`. Harness directives: `gate-test-min_specialization`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with trait selection, coherence, associated item normalization, and feature-gate paths for specialization. The inline annotations define 1 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Trait solver or coherence changes can alter which impl is selected or whether an overlap is accepted. Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
Visible compiletest signals: `gate-test-min_specialization`. The file contains 1 inline expected-diagnostic marker(s), including `^ ERROR implementing \`rustc_specialization_trait\` traits is unstable`.
