# Research: sources/rust/compiler/rustc_borrowck/Cargo.toml

## Purpose
This manifest defines the `rustc_borrowck` crate, the compiler crate responsible for MIR borrow checking, region inference integration, diagnostics, and optional Polonius facts.

## Important APIs/Data Structures
- Package name is `rustc_borrowck`, version `0.0.0`, edition `2024`.
- External dependencies include `either`, `itertools`, `polonius-engine`, `smallvec`, and `tracing`.
- Internal dependencies include core compiler crates such as `rustc_middle`, `rustc_mir_dataflow`, `rustc_infer`, `rustc_trait_selection`, `rustc_errors`, `rustc_hir`, `rustc_span`, and more.

## Control Flow
The manifest has no runtime control flow. It defines the compile-time dependency surface that enables borrow checking over MIR, diagnostics, dataflow, trait solving, and Polonius integration.

## Dependencies
The breadth of internal dependencies reflects borrowck's position between MIR, type inference, region inference, diagnostics, and session infrastructure. `polonius-engine` is available for experimental output facts, and `smallvec` uses `union` and `may_dangle` features.

## Integration Points
The crate is part of the rustc compiler workspace and is called by compiler queries around MIR borrow checking. Its manifest dependencies must remain consistent with modules that re-export consumer APIs and compute constraints.

## Risks
Dependency changes can cause widespread bootstrap impact because borrowck sits on critical compiler paths. Version or feature changes to `polonius-engine`, `itertools`, or `smallvec` can affect performance and API compatibility.

## Test/Build Signals
Cargo check or bootstrap will catch manifest/API mismatches. Borrow checker UI tests and compiler perf runs are the meaningful behavioral signals after dependency or feature changes.
