# Research: sources/rust/tests/ui/repr/repr-align-assign.rs

## Purpose
This negative UI test covers representation attribute checking for `repr align assign`. It verifies which `repr(...)` forms are accepted on structs, enums, unions, functions, packed/aligned items, transparent wrappers, and related diagnostic paths.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `A`, struct `B`, fn `main`. Main semantic features: array repeat expressions, representation attributes. The source is small and purpose-built: 11 physical lines, 7 nonblank lines, 3 attribute/directive-style Rust attribute lines, and 2 inline diagnostic marker lines. Representative code fragments: `#![allow(dead_code)]`; `#[repr(align=8)]`; `struct A(u64);`; `#[repr(align="8")]`; `struct B(u64);`; `fn main() {}`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repr/repr-align-assign.rs`.

## Risks
Risk is in layout validation order and attribute gating; representation checks can be preempted by earlier errors, so changes may move diagnostics or accept unsupported layout combinations. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ run-rustfix; #![allow(dead_code)]; #[repr(align=8)] //~ ERROR incorrect `repr(align)` attribute format; #[repr(align="8")] //~ ERROR incorrect `repr(align)` attribute format. Expected diagnostics include: `ERROR incorrect repr(align) attribute format`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
