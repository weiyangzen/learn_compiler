# Research: sources/rust/tests/ui/repr/repr-empty-packed.rs

## Purpose
This negative UI test covers representation attribute checking for `repr empty packed`. It verifies which `repr(...)` forms are accepted on structs, enums, unions, functions, packed/aligned items, transparent wrappers, and related diagnostic paths.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: enum `Foo`. Main semantic features: array repeat expressions, representation attributes. The source is small and purpose-built: 9 physical lines, 8 nonblank lines, 3 attribute/directive-style Rust attribute lines, and 2 inline diagnostic marker lines. Representative code fragments: `#![deny(unused_attributes)]`; `#[repr()]`; `#[repr(packed)]`; `pub enum Foo {`; `Bar,`; `Baz(i32),`.

## Control Flow
The test is mostly declaration-oriented; compiler behavior is triggered by parsing, type checking, resolving, or validating item definitions rather than by runtime execution. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repr/repr-empty-packed.rs`.

## Risks
Risk is in layout validation order and attribute gating; representation checks can be preempted by earlier errors, so changes may move diagnostics or accept unsupported layout combinations. The file has 2 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ compile-flags: --crate-type=lib; #![deny(unused_attributes)]; #[repr()] //~ ERROR unused attribute; #[repr(packed)] //~ ERROR attribute should be applied to a struct or union. Expected diagnostics include: `ERROR unused attribute`; `ERROR attribute should be applied to a struct or union`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
