# Research: sources/rust/tests/ui/resolve/extern-prelude-fail.rs

## Purpose
This negative UI test covers Rust name resolution for `extern prelude fail`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 10 physical lines, 8 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 2 inline diagnostic marker lines. Representative code fragments: `fn main() {`; `use extern_prelude::S;`; `let s = ::extern_prelude::S;`; `}`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `@ aux-build:extern-prelude.rs`, `use extern_prelude::S`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/extern-prelude-fail.rs`. Its `aux-build` directive links it to a companion crate during the test build.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 2 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ edition: 2015; @ compile-flags:--extern extern_prelude; @ aux-build:extern-prelude.rs. Expected diagnostics include: `ERROR unresolved import extern_prelude`; `ERROR cannot find module or crate extern_prelude`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
