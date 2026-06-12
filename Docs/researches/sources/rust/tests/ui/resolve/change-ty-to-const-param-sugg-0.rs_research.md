# Research: sources/rust/tests/ui/resolve/change-ty-to-const-param-sugg-0.rs

## Purpose
This negative UI test covers Rust name resolution for `change ty to const param sugg 0`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `make`, struct `Array`, fn `main`. Main semantic features: associated types/projections, array repeat expressions. The source is small and purpose-built: 10 physical lines, 8 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 5 inline diagnostic marker lines. Representative code fragments: `fn make<N: u32>() {}`; `struct Array<N: usize>([bool; N]);`; `fn main() {}`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/change-ty-to-const-param-sugg-0.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 4 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR expected trait, found builtin type u32`; `HELP you might have meant to write a const parameter here`; `ERROR expected trait, found builtin type usize`; `ERROR expected value, found type parameter N`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
