# Research: sources/rust/tests/ui/resolve/enum-expected-value-suggest-variants.rs

## Purpose
This negative UI test covers Rust name resolution for `enum expected value suggest variants`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: enum `Foo`, enum `Bar`, fn `main`. Main semantic features: associated types/projections, name resolution and imports. The source is small and purpose-built: 59 physical lines, 49 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 23 inline diagnostic marker lines. Representative code fragments: `enum Foo {`; `A(u32),`; `B(u32),`; `}`; `enum Bar {`; `C(u32),`.

## Control Flow
The file uses `main` as the primary test entry point. A `match` expression drives branch-sensitive checking. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/enum-expected-value-suggest-variants.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 12 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ edition:2015. Expected diagnostics include: `HELP consider importing this tuple variant`; `ERROR expected function`; `HELP try to construct one of the enum's variants`; `ERROR expected value, found enum Foo`; `HELP use the path separator to refer to a variant`; `HELP the following enum variants are available`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
