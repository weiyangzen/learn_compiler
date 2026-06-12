# Research: sources/rust/tests/ui/resolve/bad-expr-path2.rs

## Purpose
This negative UI test covers Rust name resolution for `bad expr path2`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `main`. Main semantic features: associated types/projections, name resolution and imports. The source is small and purpose-built: 10 physical lines, 9 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 4 inline diagnostic marker lines. Representative code fragments: `mod m1 {`; `pub mod arguments {}`; `}`; `fn main(arguments: Vec<String>) {`; `log(debug, m1::arguments);`; `}`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `mod m1 {`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/bad-expr-path2.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 4 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR main function has wrong type`; `ERROR cannot find function log in this scope`; `ERROR cannot find value debug in this scope`; `ERROR expected value, found module m1::arguments`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
