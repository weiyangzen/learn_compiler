# Research: sources/rust/tests/ui/resolve/resolve-self-in-impl-2.rs

## Purpose
This negative UI test covers Rust name resolution for `resolve self in impl 2`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `S`, trait `Tr`, fn `main`. Main semantic features: associated types/projections, name resolution and imports. The source is small and purpose-built: 7 physical lines, 5 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 2 inline diagnostic marker lines. Representative code fragments: `struct S<T = u8>(T);`; `trait Tr<T = u8> {}`; `impl Self for S {}`; `impl Self::N for S {}`; `fn main() {}`.

## Control Flow
The file uses `main` as the primary test entry point. One or more `impl` blocks connect declarations to methods, trait implementations, or inherent associated items. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/resolve-self-in-impl-2.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 2 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR expected trait, found self type Self`; `ERROR cannot find trait N in Self`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
