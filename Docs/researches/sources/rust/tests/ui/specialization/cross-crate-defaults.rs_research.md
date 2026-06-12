# Research: sources/rust/tests/ui/specialization/cross-crate-defaults.rs

## Purpose
This UI test captures specialization/default impl selection, default item behavior, extern item linkage for `cross-crate-defaults`. The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 4 functions, 2 impls, 2 structs. Key names: `struct LocalDefault`, `struct LocalOverride`, `impl Foo for LocalDefault`, `impl Foo for LocalOverride`, `function foo`, `function test_foo`, `function test_bar`, `function main`. Important attributes/features: `feature(specialization)`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `foo`, `test_foo`, `test_bar`. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
Explicit dependencies/imports: `extern crate cross_crates_defaults`, `use cross_crates_defaults::*`. Crate-level or lint attributes affect compilation: `feature(specialization)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with trait selection, coherence, associated item normalization, and feature-gate paths for specialization. The expected contract is successful compilation and execution under compiletest.

## Risks
Trait solver or coherence changes can alter which impl is selected or whether an overlap is accepted.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
