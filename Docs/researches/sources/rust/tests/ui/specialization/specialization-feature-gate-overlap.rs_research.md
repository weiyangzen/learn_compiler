# Research: sources/rust/tests/ui/specialization/specialization-feature-gate-overlap.rs

## Purpose
This UI test captures specialization/default impl selection, impl overlap detection, trait solving for `specialization-feature-gate-overlap`. The leading source comment states: Check that writing an overlapping impl is not allow unless specialization is ungated. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 4 functions, 2 impls, 1 trait. Key names: `trait Foo`, `function foo`, `impl Foo for T`, `function foo`, `impl Foo for u8`, `function foo`, `function main`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `foo`, `foo`, `foo`. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Harness directives: `gate-test-specialization`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with trait selection, coherence, associated item normalization, and feature-gate paths for specialization. The inline annotations define 1 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Trait solver or coherence changes can alter which impl is selected or whether an overlap is accepted. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
Visible compiletest signals: `gate-test-specialization`. The file contains 1 inline expected-diagnostic marker(s), including `ERROR E0119`.
