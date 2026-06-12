# Research: sources/rust/tests/ui/specialization/specialization-cross-crate.rs

## Purpose
This UI test captures specialization/default impl selection, default item behavior, static item semantics for `specialization-cross-crate`. The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 3 functions, 4 impls, 2 statics, 4 structs. Key names: `struct NotClone`, `struct MarkedAndClone`, `impl MyMarker for MarkedAndClone`, `struct MyType`, `impl Foo for MyType<T>`, `function foo`, `static str`, `impl Foo for MyType<u8>`, `function foo`, `static str`, `struct MyOtherType`, `impl Foo for MyOtherType`, `function main`. Important attributes/features: `feature(specialization)`, `allow(dead_code)`. The source uses specialization syntax such as `default impl` or default trait items, so the important semantic unit is the relationship between a blanket implementation and a more specific implementation. Static items are central data structures; their initializer types, lifetimes, and address/value use are the main compiler inputs.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `foo`, `foo`. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
Explicit dependencies/imports: `extern crate specialization_cross_crate`, `use specialization_cross_crate::*`. Crate-level or lint attributes affect compilation: `feature(specialization)`, `allow(dead_code)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with trait selection, coherence, associated item normalization, and feature-gate paths for specialization. The expected contract is successful compilation and execution under compiletest.

## Risks
Trait solver or coherence changes can alter which impl is selected or whether an overlap is accepted. Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
