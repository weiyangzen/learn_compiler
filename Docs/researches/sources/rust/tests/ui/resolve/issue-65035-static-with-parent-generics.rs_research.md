# Research: sources/rust/tests/ui/resolve/issue-65035-static-with-parent-generics.rs

## Purpose
This negative UI test covers Rust name resolution for `issue 65035 static with parent generics`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `f`, const/static `a`, fn `g`, fn `h`, const/static `N`, fn `i`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 26 physical lines, 22 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 5 inline diagnostic marker lines. Representative code fragments: `fn f<T>() {`; `extern "C" {`; `static a: *const T;`; `}`; `}`; `fn g<T: Default>() {`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/issue-65035-static-with-parent-generics.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR can't use generic parameters from outer item`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
