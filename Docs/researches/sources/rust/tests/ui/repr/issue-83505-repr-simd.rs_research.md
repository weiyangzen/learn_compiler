# Research: sources/rust/tests/ui/repr/issue-83505-repr-simd.rs

## Purpose
This negative UI test covers representation attribute checking for `issue 83505 repr simd`. It verifies which `repr(...)` forms are accepted on structs, enums, unions, functions, packed/aligned items, transparent wrappers, and related diagnostic paths.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: enum `Es`, const/static `CLs`. Main semantic features: array repeat expressions, representation attributes. The source is small and purpose-built: 12 physical lines, 9 nonblank lines, 2 attribute/directive-style Rust attribute lines, and 4 inline diagnostic marker lines. Representative code fragments: `#![crate_type="lib"]`; `#[repr(simd)]`; `enum Es {}`; `static CLs: Es;`.

## Control Flow
Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repr/issue-83505-repr-simd.rs`.

## Risks
Risk is in layout validation order and attribute gating; representation checks can be preempted by earlier errors, so changes may move diagnostics or accept unsupported layout combinations. The file has 4 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: #[repr(simd)]. Expected diagnostics include: `ERROR: attribute should be applied to a struct [E0517]`; `ERROR: unsupported representation for zero-variant enum [E0084]`; `ERROR: SIMD types are experimental and possibly buggy [E0658]`; `ERROR: free static item without body`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
