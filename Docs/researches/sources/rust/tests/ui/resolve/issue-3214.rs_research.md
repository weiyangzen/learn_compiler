# Research: sources/rust/tests/ui/resolve/issue-3214.rs

## Purpose
This negative UI test covers Rust name resolution for `issue 3214`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `foo`, struct `Foo`, fn `drop`, fn `main`. Main semantic features: associated types/projections, name resolution and imports. The source is small and purpose-built: 11 physical lines, 10 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 2 inline diagnostic marker lines. Representative code fragments: `fn foo<T>() {`; `struct Foo {`; `x: T,`; `}`; `impl<T> Drop for Foo<T> {`; `fn drop(&mut self) {}`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/issue-3214.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 2 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR can't use generic parameters from outer item`; `ERROR struct takes 0 generic arguments but 1 generic argument`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
