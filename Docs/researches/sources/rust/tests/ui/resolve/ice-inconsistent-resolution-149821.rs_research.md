# Research: sources/rust/tests/ui/resolve/ice-inconsistent-resolution-149821.rs

## Purpose
This negative UI test covers Rust name resolution for `ice inconsistent resolution 149821`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: macro `define_other_core`, fn `main`. Main semantic features: associated types/projections, name resolution and imports. The source is small and purpose-built: 17 physical lines, 13 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 1 inline diagnostic marker lines. Representative code fragments: `mod m {`; `use crate::*;`; `use core;`; `}`; `macro_rules! define_other_core {`; `() => {`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `mod m {`, `use crate::*`, `use core`, `extern crate std as core`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/ice-inconsistent-resolution-149821.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ edition: 2024. Expected diagnostics include: `ERROR macro-expanded extern crate items cannot shadow names passed with --extern`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
