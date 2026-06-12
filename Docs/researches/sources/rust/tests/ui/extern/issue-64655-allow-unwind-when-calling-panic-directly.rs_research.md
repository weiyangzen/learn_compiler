# Research: sources/rust/tests/ui/extern/issue-64655-allow-unwind-when-calling-panic-directly.rs

## Purpose
This report covers only the listed source file. The file regresses panic unwinding and destructor execution when core panicking is called directly under LTO modes.

## Important APIs/Data Structures
Key source-level items detected:
- `extern crate std;`
- `fn main() {`
- `static SHARED: AtomicUsize = AtomicUsize::new(0);`
- `struct Droppable;`
- `impl Drop for Droppable {`
- `fn drop(&mut self) {`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers. Runtime panic behavior is intentional and is checked by run-fail or thread-join assertions where applicable. Runtime assertions validate the expected ABI, pointer, equality, or unwinding behavior.

## Dependencies
- needs-unwind
- needs-threads
- revisions: no thin fat
- [no]compile-flags: -C lto=no
- [thin]compile-flags: -C lto=thin
- [fat]compile-flags: -C lto=fat
- ignore-backends: gcc
- crate attribute `#![no_std]`
- feature gate(s): panic_internals
- extern crate std
- standard library paths via `std::`
- core library paths via `core::`

## Integration Points
- Compiletest mode: run-pass.
- Revision-specific compile flags multiply this source into several compiletest cases.

## Risks
- Runtime behavior matters, so optimizer, panic strategy, target ABI, and harness settings can affect the result.
- Auxiliary crate names and output filenames must stay aligned with compiletest conventions.

## Test/Build Signals
- //@ run-pass
- //@ needs-unwind
- //@ needs-threads
- //@ no-prefer-dynamic
- //@ revisions: no thin fat
- //@[no]compile-flags: -C lto=no
- //@[thin]compile-flags: -C lto=thin
- //@[fat]compile-flags: -C lto=fat
- //@ ignore-backends: gcc
- #![feature(panic_internals)]
- #![no_std]
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=0, notes/help=0.
