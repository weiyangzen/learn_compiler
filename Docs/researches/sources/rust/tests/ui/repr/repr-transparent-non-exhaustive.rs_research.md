# Research: sources/rust/tests/ui/repr/repr-transparent-non-exhaustive.rs

## Purpose
This negative UI test covers representation attribute checking for `repr transparent non exhaustive`. It verifies which `repr(...)` forms are accepted on structs, enums, unions, functions, packed/aligned items, transparent wrappers, and related diagnostic paths.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `InternalPrivate`, struct `InternalNonExhaustive`, struct `InternalIndirection`, type `Sized`, trait `Trait`, type `Assoc`, struct `T1`, struct `T2`, struct `T3`, struct `T4`, struct `T5`, struct `T6`, struct `T6a`, struct `T7`, struct `T8`, struct `T9`, struct `T10`, struct `T11`. Main semantic features: associated types/projections, array repeat expressions, representation attributes, name resolution and imports. The source is small and purpose-built: 148 physical lines, 117 nonblank lines, 28 attribute/directive-style Rust attribute lines, and 34 inline diagnostic marker lines. Representative code fragments: `#![deny(repr_transparent_non_zst_fields)]`; `extern crate repr_transparent_non_exhaustive;`; `use repr_transparent_non_exhaustive::{`; `Private,`; `NonExhaustive,`; `NonExhaustiveEnum,`.

## Control Flow
The file uses `main` as the primary test entry point. One or more `impl` blocks connect declarations to methods, trait implementations, or inherent associated items. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `@ aux-build: repr-transparent-non-exhaustive.rs`, `extern crate repr_transparent_non_exhaustive`, `use repr_transparent_non_exhaustive::{`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repr/repr-transparent-non-exhaustive.rs`. Its `aux-build` directive links it to a companion crate during the test build.

## Risks
Risk is in layout validation order and attribute gating; representation checks can be preempted by earlier errors, so changes may move diagnostics or accept unsupported layout combinations. The file has 3 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: #![deny(repr_transparent_non_zst_fields)]; @ aux-build: repr-transparent-non-exhaustive.rs; #[repr(transparent)]. Expected diagnostics include: `ERROR zero-sized fields in repr(transparent) cannot contain external types with private fields`; `WARN this was previously accepted by the compiler`; `ERROR zero-sized fields in repr(transparent) cannot contain external non-exhaustive types`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
