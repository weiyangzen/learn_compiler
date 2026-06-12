# Research: sources/rust/tests/ui/resolve/resolve-bad-visibility.rs

## Purpose
This negative UI test covers Rust name resolution for `resolve bad visibility`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: enum `E`, trait `Tr`, struct `S`, struct `Z`, struct `F`, struct `G`, struct `H`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 14 physical lines, 11 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 5 inline diagnostic marker lines. Representative code fragments: `enum E {}`; `trait Tr {}`; `pub(in E) struct S;`; `pub(in Tr) struct Z;`; `pub(in std::vec) struct F;`; `pub(in nonexistent) struct G;`.

## Control Flow
The file uses `main` as the primary test entry point. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `mod too_soon {}`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/resolve-bad-visibility.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 5 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ edition: 2015. Expected diagnostics include: `ERROR expected module, found enum ::E`; `ERROR expected module, found trait ::Tr`; `ERROR visibilities can only be restricted to ancestor modules`; `ERROR cannot find`; `ERROR visibilities can only be restricted`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
