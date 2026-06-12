# Research: sources/rust/tests/ui/repr/align-with-extern-c-fn.rs

## Purpose
This positive/auxiliary UI test covers representation attribute checking for `align with extern c fn`. It verifies which `repr(...)` forms are accepted on structs, enums, unions, functions, packed/aligned items, transparent wrappers, and related diagnostic paths.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `A`, fn `foo`, fn `main`. Main semantic features: array repeat expressions, representation attributes. The source is small and purpose-built: 15 physical lines, 10 nonblank lines, 3 attribute/directive-style Rust attribute lines, and 0 inline diagnostic marker lines. Representative code fragments: `#![allow(unused_variables)]`; `#[repr(align(16))]`; `pub struct A(#[allow(dead_code)] i64);`; `#[allow(improper_ctypes_definitions)]`; `pub extern "C" fn foo(x: A) {}`; `fn main() {`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repr/align-with-extern-c-fn.rs`.

## Risks
Risk is in layout validation order and attribute gating; representation checks can be preempted by earlier errors, so changes may move diagnostics or accept unsupported layout combinations. There are no inline expected-error annotations, so the main risk is unintended failure of a pass/build/auxiliary case.

## Test/Build Signals
Harness directives/attributes: @ run-pass; #![allow(unused_variables)]; #[repr(align(16))]; #[allow(improper_ctypes_definitions)]. No `//~` diagnostic annotations appear, indicating a pass-style or auxiliary source unless external harness metadata says otherwise. Pass/build markers in the source are the strongest success signal.
