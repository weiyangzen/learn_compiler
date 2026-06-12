# Research: sources/rust/tests/ui/repr/repr-transparent-issue-87496.rs

## Purpose
This negative UI test covers representation attribute checking for `repr transparent issue 87496`. It verifies which `repr(...)` forms are accepted on structs, enums, unions, functions, packed/aligned items, transparent wrappers, and related diagnostic paths.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `TransparentCustomZst`, fn `good17`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, representation attributes. The source is small and purpose-built: 12 physical lines, 9 nonblank lines, 1 attribute/directive-style Rust attribute lines, and 1 inline diagnostic marker lines. Representative code fragments: `#[repr(transparent)]`; `struct TransparentCustomZst(());`; `extern "C" {`; `fn good17(p: TransparentCustomZst);`; `}`; `fn main() {}`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repr/repr-transparent-issue-87496.rs`.

## Risks
Risk is in layout validation order and attribute gating; representation checks can be preempted by earlier errors, so changes may move diagnostics or accept unsupported layout combinations. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ check-pass; #[repr(transparent)]. Expected diagnostics include: `WARNING: extern block uses type TransparentCustomZst, which is not FFI-safe`. Pass/build markers in the source are the strongest success signal.
