# Research: sources/rust/tests/ui/repr/malformed-repr-hints.rs

## Purpose
This negative UI test covers representation attribute checking for `malformed repr hints`. It verifies which `repr(...)` forms are accepted on structs, enums, unions, functions, packed/aligned items, transparent wrappers, and related diagnostic paths.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `S1`, struct `S2`, struct `S3`, struct `S4`, struct `S5`, enum `E1`, enum `E2`, enum `E3`, fn `main`. Main semantic features: array repeat expressions, representation attributes. The source is small and purpose-built: 43 physical lines, 33 nonblank lines, 10 attribute/directive-style Rust attribute lines, and 10 inline diagnostic marker lines. Representative code fragments: `#[repr(packed())]`; `struct S1;`; `#[repr(align)]`; `struct S2;`; `#[repr(align(2, 4))]`; `struct S3;`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repr/malformed-repr-hints.rs`.

## Risks
Risk is in layout validation order and attribute gating; representation checks can be preempted by earlier errors, so changes may move diagnostics or accept unsupported layout combinations. The file has 4 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ compile-flags: -Zdeduplicate-diagnostics=yes; #[repr(packed())]; #[repr(align)]; #[repr(align(2, 4))]; #[repr(align())]; #[repr(Rust(u8))]; #[repr(Rust(0))]; #[repr(Rust = 0)]. Expected diagnostics include: `ERROR: incorrect repr(packed) attribute format`; `ERROR: invalid repr(align) attribute`; `ERROR: incorrect repr(align) attribute format`; `ERROR: invalid representation hint`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
