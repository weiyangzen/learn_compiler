# Research: sources/rust/tests/ui/repr/explicit-rust-repr-conflicts.rs

## Purpose
This negative UI test covers representation attribute checking for `explicit rust repr conflicts`. It verifies which `repr(...)` forms are accepted on structs, enums, unions, functions, packed/aligned items, transparent wrappers, and related diagnostic paths.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `S`, struct `T`, enum `U`, struct `F32x4`, fn `main`. Main semantic features: array repeat expressions, representation attributes. The source is small and purpose-built: 23 physical lines, 18 nonblank lines, 5 attribute/directive-style Rust attribute lines, and 5 inline diagnostic marker lines. Representative code fragments: `#[repr(C, Rust)]`; `struct S {`; `a: i32,`; `}`; `#[repr(Rust)]`; `#[repr(C)]`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repr/explicit-rust-repr-conflicts.rs`.

## Risks
Risk is in layout validation order and attribute gating; representation checks can be preempted by earlier errors, so changes may move diagnostics or accept unsupported layout combinations. The file has 2 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: #[repr(C, Rust)] //~ ERROR conflicting representation hints; #[repr(Rust)] //~ ERROR conflicting representation hints; #[repr(C)]; #[repr(Rust, u64)] //~ ERROR conflicting representation hints; #[repr(Rust, simd)]. Expected diagnostics include: `ERROR conflicting representation hints`; `ERROR SIMD types are experimental and possibly buggy`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
