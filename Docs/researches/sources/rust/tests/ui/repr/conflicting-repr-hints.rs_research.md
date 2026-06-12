# Research: sources/rust/tests/ui/repr/conflicting-repr-hints.rs

## Purpose
This negative UI test covers representation attribute checking for `conflicting repr hints`. It verifies which `repr(...)` forms are accepted on structs, enums, unions, functions, packed/aligned items, transparent wrappers, and related diagnostic paths.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: enum `A`, enum `B`, enum `C`, enum `D`, struct `E`, struct `F`, struct `G`, struct `H`, struct `I`, struct `J`, struct `K`, union `X`, union `Y`, union `Z`, struct `S`, union `U`, const/static `B`, const/static `A`. Main semantic features: associated types/projections, array repeat expressions, representation attributes. The source is small and purpose-built: 80 physical lines, 62 nonblank lines, 22 attribute/directive-style Rust attribute lines, and 14 inline diagnostic marker lines. Representative code fragments: `#![allow(dead_code)]`; `#[repr(C)]`; `enum A {`; `A,`; `}`; `#[repr(u64)]`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repr/conflicting-repr-hints.rs`.

## Risks
Risk is in layout validation order and attribute gating; representation checks can be preempted by earlier errors, so changes may move diagnostics or accept unsupported layout combinations. The file has 4 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: #![allow(dead_code)]; #[repr(C)]; #[repr(u64)]; #[repr(C, u64)] //~ ERROR conflicting representation hints; #[repr(u32, u64)] //~ ERROR conflicting representation hints; #[repr(C, packed)]; #[repr(packed, align(8))]; #[repr(packed)]. Expected diagnostics include: `ERROR conflicting representation hints`; `WARN this was previously accepted`; `ERROR type has conflicting packed and align representation hints`; `ERROR type has conflicting packed representation hints`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
