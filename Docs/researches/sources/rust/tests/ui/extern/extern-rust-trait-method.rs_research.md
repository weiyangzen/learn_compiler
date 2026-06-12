# Research: sources/rust/tests/ui/extern/extern-rust-trait-method.rs

## Purpose
This report covers only the listed source file. The file checks unsafe extern Rust trait methods and impl methods.

## Important APIs/Data Structures
Key source-level items detected:
- `trait T {`
- `unsafe extern "Rust" fn foo(&self);`
- `impl T for () {`
- `unsafe extern "Rust" fn foo(&self) {}`
- `fn main() {}`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- No auxiliary crates or unusual dependencies; it relies on the standard compiletest/rustc UI harness.

## Integration Points
- Compiletest mode: check-pass.

## Risks
- The main risk is accidental broadening or narrowing of the compiler behavior this small regression test is pinning down.

## Test/Build Signals
- //@ check-pass
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=0, notes/help=0.
