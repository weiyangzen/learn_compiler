# Research: sources/rust/tests/ui/resolve/resolve-unknown-trait.rs

## Purpose
This negative UI test covers Rust name resolution for `resolve unknown trait`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: trait `NewTrait`, fn `f`, fn `main`. Main semantic features: associated types/projections. The source is small and purpose-built: 10 physical lines, 7 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 3 inline diagnostic marker lines. Representative code fragments: `trait NewTrait : SomeNonExistentTrait {}`; `impl SomeNonExistentTrait for isize {}`; `fn f<T:SomeNonExistentTrait>() {}`; `fn main() {}`.

## Control Flow
The file uses `main` as the primary test entry point. One or more `impl` blocks connect declarations to methods, trait implementations, or inherent associated items. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/resolve-unknown-trait.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR cannot find trait SomeNonExistentTrait in this scope`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
