# Research: sources/rust/tests/ui/consts/const-ref-to-static-linux-vtable.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const ref to static linux vtable`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking.

## Important APIs/Data Structures
- `struct ThisModule` is declared in `struct ThisModule(i32);`.
- `trait Module` is declared in `trait Module {`.
- `const THIS_MODULE_PTR` is declared in `const THIS_MODULE_PTR: *mut ThisModule;`.
- `struct MyModule` is declared in `struct MyModule;`.
- `static mut` is declared in `static mut THIS_MODULE: ThisModule;`.
- `impl` block exercises trait/type behavior through `impl Module for MyModule {`.
- `const THIS_MODULE_PTR` is declared in `const THIS_MODULE_PTR: *mut ThisModule = unsafe { addr_of_mut!(THIS_MODULE) };`.
- `struct Vtable` is declared in `struct Vtable {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 2 named const item(s).
- defines 1 static item(s).
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- `use std::ptr::addr_of_mut;`
- contains an `extern` block for foreign item linkage.
- uses macro invocation `addr_of_mut!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ check-pass`; `#[repr(C)]`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
