# Research: sources/rust/tests/ui/resolve/shadow-const-param.rs

## Purpose
This negative UI test covers Rust name resolution for `shadow const param`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `foo`, const/static `N`, fn `bar`, fn `main`. Main semantic features: associated types/projections, array repeat expressions. The source is small and purpose-built: 20 physical lines, 17 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 2 inline diagnostic marker lines. Representative code fragments: `fn foo<const N: i32>(i: i32) -> bool {`; `match i {`; `N @ _ => true,`; `}`; `}`; `fn bar<const N: i32>(i: i32) -> bool {`.

## Control Flow
The file uses `main` as the primary test entry point. A `match` expression drives branch-sensitive checking. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/shadow-const-param.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 2 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR: match bindings cannot shadow const parameters [E0530]`; `ERROR: let bindings cannot shadow const parameters [E0530]`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
