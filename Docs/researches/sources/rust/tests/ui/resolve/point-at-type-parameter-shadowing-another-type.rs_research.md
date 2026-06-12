# Research: sources/rust/tests/ui/resolve/point-at-type-parameter-shadowing-another-type.rs

## Purpose
This negative UI test covers Rust name resolution for `point at type parameter shadowing another type`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: trait `Foo`, fn `foo`, struct `Bar`, struct `Baz`, fn `main`. Main semantic features: associated types/projections. The source is small and purpose-built: 21 physical lines, 17 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 1 inline diagnostic marker lines. Representative code fragments: `trait Foo<T> {`; `fn foo(&self, name: T) -> usize;`; `}`; `struct Bar {`; `baz: Baz,`; `}`.

## Control Flow
The file uses `main` as the primary test entry point. A `match` expression drives branch-sensitive checking. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/point-at-type-parameter-shadowing-another-type.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR expected struct, variant or union type, found type parameter Baz`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
