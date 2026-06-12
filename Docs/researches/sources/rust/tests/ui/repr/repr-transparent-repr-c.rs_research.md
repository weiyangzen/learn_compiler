# Research: sources/rust/tests/ui/repr/repr-transparent-repr-c.rs

## Purpose
This negative UI test covers representation attribute checking for `repr transparent repr c`. It verifies which `repr(...)` forms are accepted on structs, enums, unions, functions, packed/aligned items, transparent wrappers, and related diagnostic paths.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `ReprC1Zst`, type `Sized`, struct `T1`, struct `T2`, struct `T3`, struct `T5`, struct `T6`, struct `T7`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, representation attributes. The source is small and purpose-built: 32 physical lines, 25 nonblank lines, 8 attribute/directive-style Rust attribute lines, and 6 inline diagnostic marker lines. Representative code fragments: `#![deny(repr_transparent_non_zst_fields)]`; `#[repr(C)]`; `pub struct ReprC1Zst {`; `pub _f: (),`; `}`; `pub type Sized = i32;`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repr/repr-transparent-repr-c.rs`.

## Risks
Risk is in layout validation order and attribute gating; representation checks can be preempted by earlier errors, so changes may move diagnostics or accept unsupported layout combinations. The file has 2 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: #![deny(repr_transparent_non_zst_fields)]; #[repr(C)]; #[repr(transparent)]. Expected diagnostics include: `ERROR zero-sized fields in repr(transparent) cannot contain repr(C) types`; `WARN this was previously accepted by the compiler`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
