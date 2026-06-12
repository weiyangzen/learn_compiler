# Research: sources/rust/tests/ui/repr/invalid_repr_list_help.rs

## Purpose
This negative UI test covers representation attribute checking for `invalid repr list help`. It verifies which `repr(...)` forms are accepted on structs, enums, unions, functions, packed/aligned items, transparent wrappers, and related diagnostic paths.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `OwO`, struct `OwO2`, struct `OwO3`, enum `OwO4`, struct `Owo5`. Main semantic features: associated types/projections, array repeat expressions, representation attributes. The source is small and purpose-built: 22 physical lines, 17 nonblank lines, 8 attribute/directive-style Rust attribute lines, and 6 inline diagnostic marker lines. Representative code fragments: `#![deny(invalid_doc_attributes)]`; `#![crate_type = "lib"]`; `#[repr(uwu)]`; `pub struct OwO;`; `#[repr(uwu = "a")]`; `pub struct OwO2(i32);`.

## Control Flow
The test is mostly declaration-oriented; compiler behavior is triggered by parsing, type checking, resolving, or validating item definitions rather than by runtime execution. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repr/invalid_repr_list_help.rs`.

## Risks
Risk is in layout validation order and attribute gating; representation checks can be preempted by earlier errors, so changes may move diagnostics or accept unsupported layout combinations. The file has 2 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: #![deny(invalid_doc_attributes)]; #[repr(uwu)] //~ERROR: unrecognized representation hint; #[repr(uwu = "a")] //~ERROR: unrecognized representation hint; #[repr(uwu(4))] //~ERROR: unrecognized representation hint; #[repr(uwu, u8)] //~ERROR: unrecognized representation hint. Expected diagnostics include: `ERROR: unrecognized representation hint`; `ERROR: unknown doc attribute`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
