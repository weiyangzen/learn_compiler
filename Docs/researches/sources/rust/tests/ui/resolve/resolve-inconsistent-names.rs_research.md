# Research: sources/rust/tests/ui/resolve/resolve-inconsistent-names.rs

## Purpose
This negative UI test covers Rust name resolution for `resolve inconsistent names`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: enum `E`, const/static `CONST1`, const/static `Const2`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 37 physical lines, 32 nonblank lines, 1 attribute/directive-style Rust attribute lines, and 12 inline diagnostic marker lines. Representative code fragments: `#![allow(non_camel_case_types)]`; `enum E { A, B, c }`; `pub mod m {`; `const CONST1: usize = 10;`; `pub const Const2: usize = 20;`; `}`.

## Control Flow
The file uses `main` as the primary test entry point. A `match` expression drives branch-sensitive checking. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/resolve-inconsistent-names.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 12 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ edition:2015; #![allow(non_camel_case_types)]. Expected diagnostics include: `ERROR variable a is not bound in all patterns`; `ERROR variable b is not bound in all patterns`; `ERROR variable A is not bound in all patterns`; `ERROR variable B is not bound in all patterns`; `ERROR variable B is bound inconsistently`; `ERROR mismatched types`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
