# Research: sources/rust/tests/ui/resolve/empty-struct-braces-expr.rs

## Purpose
This negative UI test covers Rust name resolution for `empty struct braces expr`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `Empty1`, enum `E`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 29 physical lines, 22 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 9 inline diagnostic marker lines. Representative code fragments: `extern crate empty_struct;`; `use empty_struct::*;`; `struct Empty1 {}`; `enum E {`; `Empty3 {}`; `}`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `@ aux-build:empty-struct.rs`, `extern crate empty_struct`, `use empty_struct::*`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/empty-struct-braces-expr.rs`. Its `aux-build` directive links it to a companion crate during the test build.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 7 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ aux-build:empty-struct.rs. Expected diagnostics include: `ERROR expected value, found struct Empty1`; `ERROR expected function, tuple struct or tuple variant, found struct Empty1`; `ERROR expected value, found struct variant E::Empty3`; `ERROR expected value, found struct XEmpty1`; `ERROR expected function, tuple struct or tuple variant, found struct XEmpty1`; `ERROR no variant, associated function, or constant named Empty3 found for enum`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
