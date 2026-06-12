# Research: sources/rust/tests/ui/resolve/issue-2356.rs

## Purpose
This negative UI test covers Rust name resolution for `issue 2356`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: trait `Groom`, fn `shave`, struct `Cat`, enum `MaybeDog`, fn `bark`, fn `clone`, fn `default`, fn `static_method`, fn `purr_louder`, fn `meow`, fn `purr`, fn `burn_whiskers`, fn `grow_older`, fn `main`. Main semantic features: associated types/projections, array repeat expressions. The source is small and purpose-built: 94 physical lines, 82 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 17 inline diagnostic marker lines. Representative code fragments: `trait Groom {`; `fn shave(other: usize);`; `}`; `pub struct Cat {`; `whiskers: isize,`; `}`.

## Control Flow
The file uses `main` as the primary test entry point. Looping code is present, so borrow scopes or name lookup are tested across repeated control-flow edges. One or more `impl` blocks connect declarations to methods, trait implementations, or inherent associated items. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/issue-2356.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 9 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR cannot find function shave`; `ERROR cannot find function clone`; `ERROR cannot find function default in this scope [E0425]`; `ERROR cannot find value whiskers`; `ERROR cannot find function purr`; `ERROR cannot find function static_method`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
