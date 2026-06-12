# Research: sources/rust/tests/ui/repr/repr-transparent-non-exhaustive-transparent-in-prose.rs

## Purpose
This positive/auxiliary UI test covers representation attribute checking for `repr transparent non exhaustive transparent in prose`. It verifies which `repr(...)` forms are accepted on structs, enums, unions, functions, packed/aligned items, transparent wrappers, and related diagnostic paths.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `ZST`, struct `TransparentWithManuallyDropZST`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, representation attributes, name resolution and imports. The source is small and purpose-built: 25 physical lines, 20 nonblank lines, 4 attribute/directive-style Rust attribute lines, and 0 inline diagnostic marker lines. Representative code fragments: `#![feature(sync_unsafe_cell)]`; `#![allow(unused)]`; `#![deny(repr_transparent_non_zst_fields)]`; `struct ZST;`; `#[repr(transparent)]`; `struct TransparentWithManuallyDropZST {`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repr/repr-transparent-non-exhaustive-transparent-in-prose.rs`.

## Risks
Risk is in layout validation order and attribute gating; representation checks can be preempted by earlier errors, so changes may move diagnostics or accept unsupported layout combinations. There are no inline expected-error annotations, so the main risk is unintended failure of a pass/build/auxiliary case.

## Test/Build Signals
Harness directives/attributes: @ check-pass; #![feature(sync_unsafe_cell)]; #![allow(unused)]; #![deny(repr_transparent_non_zst_fields)]; #[repr(transparent)]. No `//~` diagnostic annotations appear, indicating a pass-style or auxiliary source unless external harness metadata says otherwise. Pass/build markers in the source are the strongest success signal.
