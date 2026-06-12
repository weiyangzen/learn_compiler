# Research: sources/rust/tests/ui/specialization/specialization-allowed-cross-crate.rs

## Purpose
This UI test captures specialization/default impl selection, default item behavior, extern item linkage for `specialization-allowed-cross-crate`. The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 3 functions, 2 impls, 1 struct. Key names: `struct MyThingy`, `impl Go for MyThingy`, `function go`, `impl GoMut for MyThingy`, `function go_mut`, `function main`. Important attributes/features: `allow(dead_code)`, `allow(unused_variables)`, `allow(unused_imports)`, `feature(specialization)`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `go`, `go_mut`. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
Explicit dependencies/imports: `extern crate go_trait`, `use go_trait::{Go,GoMut}`, `use std::fmt::Debug`, `use std::default::Default`. Crate-level or lint attributes affect compilation: `allow(dead_code)`, `allow(unused_variables)`, `allow(unused_imports)`, `feature(specialization)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with trait selection, coherence, associated item normalization, and feature-gate paths for specialization. The expected contract is successful compilation and execution under compiletest.

## Risks
Trait solver or coherence changes can alter which impl is selected or whether an overlap is accepted.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
