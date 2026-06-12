# Research: sources/rust/tests/ui/repr/packed-struct-contains-aligned-type-73112.rs

## Purpose
This negative UI test covers representation attribute checking for `packed struct contains aligned type 73112`. It verifies which `repr(...)` forms are accepted on structs, enums, unions, functions, packed/aligned items, transparent wrappers, and related diagnostic paths.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `main`, struct `SomeStruct`. Main semantic features: associated types/projections, array repeat expressions, representation attributes, name resolution and imports. The source is small and purpose-built: 14 physical lines, 11 nonblank lines, 1 attribute/directive-style Rust attribute lines, and 1 inline diagnostic marker lines. Representative code fragments: `extern crate aux_73112;`; `fn main() {`; `use aux_73112::PageTable;`; `#[repr(C, packed)]`; `struct SomeStruct {`; `page_table: PageTable,`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `@ aux-build:aux-73112.rs`, `extern crate aux_73112`, `use aux_73112::PageTable`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repr/packed-struct-contains-aligned-type-73112.rs`. Its `aux-build` directive links it to a companion crate during the test build.

## Risks
Risk is in layout validation order and attribute gating; representation checks can be preempted by earlier errors, so changes may move diagnostics or accept unsupported layout combinations. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ aux-build:aux-73112.rs; #[repr(C, packed)]. Expected diagnostics include: `ERROR packed type cannot transitively contain a #[repr(align)] type [E0588]`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
