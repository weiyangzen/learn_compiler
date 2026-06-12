# Research: sources/rust/tests/ui/specialization/defaultimpl/specialization-trait-not-implemented.rs

## Purpose
This UI test captures specialization/default impl selection, default item behavior, static item semantics for `specialization-trait-not-implemented`. The leading source comment states: Tests that: - default impls do not have to supply all items and - a default impl does not count as an impl (in this case, an incomplete default impl). It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 4 functions, 1 impl, 3 statics, 1 struct, 1 trait. Key names: `trait Foo`, `function foo_one`, `static str`, `function foo_two`, `static str`, `struct MyStruct`, `impl Foo for T`, `function foo_one`, `static str`, `function main`. Important attributes/features: `feature(specialization)`. The source uses specialization syntax such as `default impl` or default trait items, so the important semantic unit is the relationship between a blanket implementation and a more specific implementation. Static items are central data structures; their initializer types, lifetimes, and address/value use are the main compiler inputs.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `foo_one`, `foo_two`, `foo_one`. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `feature(specialization)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with trait selection, coherence, associated item normalization, and feature-gate paths for specialization. The inline annotations define 1 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Trait solver or coherence changes can alter which impl is selected or whether an overlap is accepted. Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 1 inline expected-diagnostic marker(s), including `^ ERROR no method named \`foo_one\` found for struct \`MyStruct\` in the current scope`. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
