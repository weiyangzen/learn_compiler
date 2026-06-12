# Research: sources/rust/tests/ui/resolve/empty-struct-unit-expr.rs

## Purpose
This negative UI test covers Rust name resolution for `empty struct unit expr`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `Empty2`, enum `E`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 22 physical lines, 17 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 4 inline diagnostic marker lines. Representative code fragments: `extern crate empty_struct;`; `use empty_struct::*;`; `struct Empty2;`; `enum E {`; `Empty4,`; `}`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `@ aux-build:empty-struct.rs`, `extern crate empty_struct`, `use empty_struct::*`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/empty-struct-unit-expr.rs`. Its `aux-build` directive links it to a companion crate during the test build.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 4 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ aux-build:empty-struct.rs. Expected diagnostics include: `ERROR expected function, found struct Empty2`; `ERROR expected function, found enum variant E::Empty4 [E0618]`; `ERROR expected function, found struct XEmpty2`; `ERROR expected function, found enum variant XE::XEmpty4 [E0618]`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
