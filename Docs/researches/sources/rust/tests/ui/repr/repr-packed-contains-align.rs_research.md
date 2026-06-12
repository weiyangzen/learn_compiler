# Research: sources/rust/tests/ui/repr/repr-packed-contains-align.rs

## Purpose
This negative UI test covers representation attribute checking for `repr packed contains align`. It verifies which `repr(...)` forms are accepted on structs, enums, unions, functions, packed/aligned items, transparent wrappers, and related diagnostic paths.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `SA`, struct `SB`, union `UA`, union `UB`, struct `SC`, struct `SD`, struct `SE`, struct `SF`, union `UC`, union `UD`, union `UE`, union `UF`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, representation attributes. The source is small and purpose-built: 53 physical lines, 40 nonblank lines, 15 attribute/directive-style Rust attribute lines, and 8 inline diagnostic marker lines. Representative code fragments: `#![allow(dead_code)]`; `#[repr(align(16))]`; `#[derive(Clone, Copy)]`; `struct SA(i32);`; `#[derive(Clone, Copy)]`; `struct SB(SA);`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repr/repr-packed-contains-align.rs`.

## Risks
Risk is in layout validation order and attribute gating; representation checks can be preempted by earlier errors, so changes may move diagnostics or accept unsupported layout combinations. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: #![allow(dead_code)]; #[repr(align(16))]; #[repr(packed)]. Expected diagnostics include: `ERROR: packed type cannot transitively contain a #[repr(align)] type`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
