# Research: sources/rust/tests/ui/specialization/specialization-projection.rs

## Purpose
This UI test captures specialization/default impl selection, default item behavior, associated type projection for `specialization-projection`. The leading source comment states: Make sure we *can* project non-defaulted associated types cf ui/specialization/specialization-default-projection.rs First, do so without any use of specialization The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 3 functions, 3 impls, 2 traits, 5 type aliass. Key names: `trait Foo`, `type alias Assoc`, `impl Foo for T`, `type alias Assoc`, `function generic_foo`, `trait Bar`, `type alias Assoc`, `impl Bar for T`, `type alias Assoc`, `impl Bar for T`, `type alias Assoc`, `function generic_bar_clone`, `function main`. Important attributes/features: `allow(dead_code)`, `feature(specialization)`. The source uses specialization syntax such as `default impl` or default trait items, so the important semantic unit is the relationship between a blanket implementation and a more specific implementation.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `generic_foo`, `generic_bar_clone`. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `allow(dead_code)`, `feature(specialization)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with trait selection, coherence, associated item normalization, and feature-gate paths for specialization. The expected contract is successful compilation and execution under compiletest.

## Risks
Trait solver or coherence changes can alter which impl is selected or whether an overlap is accepted.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
