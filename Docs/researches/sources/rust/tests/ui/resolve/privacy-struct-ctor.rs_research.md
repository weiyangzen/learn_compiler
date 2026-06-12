# Research: sources/rust/tests/ui/resolve/privacy-struct-ctor.rs

## Purpose
This negative UI test covers Rust name resolution for `privacy struct ctor`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `S`, struct `S2`, struct `Z`, fn `f`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 48 physical lines, 39 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 10 inline diagnostic marker lines. Representative code fragments: `extern crate privacy_struct_ctor as xcrate;`; `mod m {`; `pub struct S(u8);`; `pub struct S2 {`; `s: u8`; `}`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `@ aux-build:privacy-struct-ctor.rs`, `extern crate privacy_struct_ctor as xcrate`, `mod m {`, `use crate::m::n::Z`, `use m::S`, `use m::S2`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/privacy-struct-ctor.rs`. Its `aux-build` directive links it to a companion crate during the test build.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 6 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ edition:2015; @ aux-build:privacy-struct-ctor.rs. Expected diagnostics include: `ERROR tuple struct constructor Z is private`; `ERROR expected value, found struct Z`; `ERROR tuple struct constructor S is private`; `ERROR expected value, found struct S`; `ERROR expected value, found struct S2`; `ERROR expected value, found struct xcrate::S`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
