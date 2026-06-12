# Research: sources/rust/tests/ui/resolve/resolve-inconsistent-binding-mode.rs

## Purpose
This negative UI test covers Rust name resolution for `resolve inconsistent binding mode`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: enum `Opts`, fn `matcher1`, fn `matcher2`, fn `matcher4`, fn `matcher5`, fn `main`. Main semantic features: associated types/projections, name resolution and imports. The source is small and purpose-built: 41 physical lines, 36 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 6 inline diagnostic marker lines. Representative code fragments: `enum Opts {`; `A(isize),`; `B(isize),`; `C(isize),`; `}`; `fn matcher1(x: Opts) {`.

## Control Flow
The file uses `main` as the primary test entry point. A `match` expression drives branch-sensitive checking. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/resolve-inconsistent-binding-mode.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 2 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR variable i is bound inconsistently`; `ERROR mismatched types`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
