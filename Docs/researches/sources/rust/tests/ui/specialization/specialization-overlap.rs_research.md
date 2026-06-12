# Research: sources/rust/tests/ui/specialization/specialization-overlap.rs

## Purpose
This UI test captures specialization/default impl selection, impl overlap detection, trait solving for `specialization-overlap`. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 5 functions, 8 impls, 4 traits. Key names: `trait Foo`, `function foo`, `impl Foo for T`, `impl Foo for Vec<T>`, `trait Bar`, `function bar`, `impl Bar for (T, u8)`, `impl Bar for (u8, T)`, `trait Baz`, `function baz`, `impl Baz<T> for u8`, `impl Baz<u8> for T`, `trait Qux`, `function qux`, and 3 more. Important attributes/features: `feature(specialization)`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `foo`, `bar`, `baz`, `qux`. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `feature(specialization)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with trait selection, coherence, associated item normalization, and feature-gate paths for specialization. The inline annotations define 4 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Trait solver or coherence changes can alter which impl is selected or whether an overlap is accepted. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 4 inline expected-diagnostic marker(s), including `ERROR E0119`, `ERROR E0119`, `ERROR E0119`, `ERROR E0119`. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
