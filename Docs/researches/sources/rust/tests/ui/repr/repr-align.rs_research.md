# Research: sources/rust/tests/ui/repr/repr-align.rs

## Purpose
This negative UI test covers representation attribute checking for `repr align`. It verifies which `repr(...)` forms are accepted on structs, enums, unions, functions, packed/aligned items, transparent wrappers, and related diagnostic paths.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `S0`, struct `S1`, struct `S2`, struct `S3`, struct `S4`, enum `E0`, enum `E1`, enum `E2`, enum `E3`, enum `E4`, fn `main`. Main semantic features: array repeat expressions, representation attributes. The source is small and purpose-built: 33 physical lines, 22 nonblank lines, 11 attribute/directive-style Rust attribute lines, and 8 inline diagnostic marker lines. Representative code fragments: `#![allow(dead_code)]`; `#[repr(align(16.0))]`; `struct S0(i32);`; `#[repr(align(15))]`; `struct S1(i32);`; `#[repr(align(4294967296))]`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repr/repr-align.rs`.

## Risks
Risk is in layout validation order and attribute gating; representation checks can be preempted by earlier errors, so changes may move diagnostics or accept unsupported layout combinations. The file has 3 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: #![allow(dead_code)]; #[repr(align(16.0))] //~ ERROR: invalid `repr(align)` attribute: not an unsuffixed integer; #[repr(align(15))] //~ ERROR: invalid `repr(align)` attribute: not a power of two; #[repr(align(4294967296))] //~ ERROR: invalid `repr(align)` attribute: larger than 2^29; #[repr(align(536870912))] // ok: this is the largest accepted alignment; #[repr(align(0))] //~ ERROR: invalid `repr(align)` attribute: not a power of two. Expected diagnostics include: `ERROR: invalid repr(align) attribute: not an unsuffixed integer`; `ERROR: invalid repr(align) attribute: not a power of two`; `ERROR: invalid repr(align) attribute: larger than 2^29`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
