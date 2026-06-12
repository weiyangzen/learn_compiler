# Research: sources/rust/tests/ui/resolve/use-self-in-inner-fn.rs

## Purpose
This negative UI test covers Rust name resolution for `use self in inner fn`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `A`, fn `banana`, fn `peach`, enum `MyEnum`, fn `do_something`, fn `do_something_extra`, fn `inner`, fn `main`. Main semantic features: associated types/projections, name resolution and imports. The source is small and purpose-built: 38 physical lines, 33 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 12 inline diagnostic marker lines. Representative code fragments: `struct A;`; `impl A {`; `fn banana(&mut self) {`; `fn peach(this: &Self) {`; `}`; `}`.

## Control Flow
The file uses `main` as the primary test entry point. Closure syntax appears, making capture and inferred closure signature behavior relevant. One or more `impl` blocks connect declarations to methods, trait implementations, or inherent associated items. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/use-self-in-inner-fn.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 6 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `NOTE Self type implicitly declared here, by this impl`; `ERROR can't use Self from outer item`; `NOTE use of Self from outer item`; `NOTE Self used in this inner function`; `HELP refer to the type directly here instead`; `NOTE nested items are independent from their`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
