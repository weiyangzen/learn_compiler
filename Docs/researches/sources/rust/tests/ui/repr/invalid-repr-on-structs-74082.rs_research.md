# Research: sources/rust/tests/ui/repr/invalid-repr-on-structs-74082.rs

## Purpose
This negative UI test covers representation attribute checking for `invalid repr on structs 74082`. It verifies which `repr(...)` forms are accepted on structs, enums, unions, functions, packed/aligned items, transparent wrappers, and related diagnostic paths.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `Foo`, struct `Bar`, fn `main`. Main semantic features: array repeat expressions, representation attributes. The source is small and purpose-built: 10 physical lines, 7 nonblank lines, 3 attribute/directive-style Rust attribute lines, and 2 inline diagnostic marker lines. Representative code fragments: `#![allow(dead_code)]`; `#[repr(i128)]`; `struct Foo;`; `#[repr(u128)]`; `struct Bar;`; `fn main() {}`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repr/invalid-repr-on-structs-74082.rs`.

## Risks
Risk is in layout validation order and attribute gating; representation checks can be preempted by earlier errors, so changes may move diagnostics or accept unsupported layout combinations. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: #![allow(dead_code)]; #[repr(i128)] //~ ERROR: attribute should be applied to an enum; #[repr(u128)] //~ ERROR: attribute should be applied to an enum. Expected diagnostics include: `ERROR: attribute should be applied to an enum`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
