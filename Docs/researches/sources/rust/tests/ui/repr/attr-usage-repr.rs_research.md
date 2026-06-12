# Research: sources/rust/tests/ui/repr/attr-usage-repr.rs

## Purpose
This negative UI test covers representation attribute checking for `attr usage repr`. It verifies which `repr(...)` forms are accepted on structs, enums, unions, functions, packed/aligned items, transparent wrappers, and related diagnostic paths.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `f`, struct `SExtern`, struct `SPacked`, struct `SSimd`, struct `SInt`, enum `EExtern`, enum `EAlign`, enum `EPacked`, enum `ESimd`, enum `EInt`, type `SirThisIsAType`, struct `EmptyReprArgumentList`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, representation attributes. The source is small and purpose-built: 56 physical lines, 43 nonblank lines, 13 attribute/directive-style Rust attribute lines, and 7 inline diagnostic marker lines. Representative code fragments: `#![feature(repr_simd)]`; `#[repr(C)]`; `fn f() {}`; `#[repr(C)]`; `struct SExtern(f64, f64);`; `#[repr(packed)]`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repr/attr-usage-repr.rs`.

## Risks
Risk is in layout validation order and attribute gating; representation checks can be preempted by earlier errors, so changes may move diagnostics or accept unsupported layout combinations. The file has 5 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: #![feature(repr_simd)]; #[repr(C)] //~ ERROR: attribute should be applied to a struct, enum, or union; #[repr(C)]; #[repr(packed)]; #[repr(simd)]; #[repr(i8)] //~ ERROR: attribute should be applied to an enum; #[repr(align(8))]; #[repr(packed)] //~ ERROR: attribute should be applied to a struct. Expected diagnostics include: `ERROR: attribute should be applied to a struct, enum, or union`; `ERROR: attribute should be applied to an enum`; `ERROR: attribute should be applied to a struct`; `ERROR attribute should be applied to a struct, enum, or union [E0517]`; `WARN unused attribute`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
