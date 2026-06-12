# Research: sources/rust/tests/ui/resolve/resolve-self-in-impl.rs

## Purpose
This negative UI test covers Rust name resolution for `resolve self in impl`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `S`, trait `Tr`, type `A`, fn `main`. Main semantic features: lifetime/region parameters, associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 21 physical lines, 18 nonblank lines, 1 attribute/directive-style Rust attribute lines, and 6 inline diagnostic marker lines. Representative code fragments: `#![feature(associated_type_defaults)]`; `struct S<T = u8>(T);`; `trait Tr<T = u8> {`; `type A = ();`; `}`; `impl Tr<Self> for S {}`.

## Control Flow
The file uses `main` as the primary test entry point. One or more `impl` blocks connect declarations to methods, trait implementations, or inherent associated items. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/resolve-self-in-impl.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 2 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: #![feature(associated_type_defaults)]; @ ignore-parallel-frontend query cycle. Expected diagnostics include: `ERROR Self is not valid in the self type of an impl block`; `ERROR cycle detected`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
