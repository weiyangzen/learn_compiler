# Research: sources/rust/tests/run-make/wasm-symbols-not-imported/foo.rs

## Purpose
- Support source for the run-make `wasm-symbols-not-imported` test, compiled or inspected by the local `rmake.rs` driver.
- Scope note: this report is based only on the listed source file `sources/rust/tests/run-make/wasm-symbols-not-imported/foo.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 14 source lines.

## Important APIs/Data Structures
- `fn foo`
- `fn panic`

## Control Flow
- uses `panic(...)`
- The surrounding harness compiles this file; any `main`, exported item, or library item supplies observable behavior for the test.

## Dependencies
- `use core::panic::PanicInfo;`
- attribute `#[crate_type = "cdylib"]`
- attribute `#[no_std]`
- attribute `#[no_mangle]`

## Integration Points
- Integrated through compiletest run-make directory `sources/rust/tests/run-make/wasm-symbols-not-imported`.
- Referenced by the sibling `rmake.rs` driver or by compiler arguments in this test directory.
- path category `run-make`
- path category `wasm-symbols-not-imported`

## Risks
- Wasm assertions are sensitive to target features, linker defaults, exported/imported symbol naming, and LLVM tool output formatting.
- Unsafe or foreign-interface constructs make signatures and generated docs sensitive to ABI and safety rendering rules.
- `no_std` coverage can miss assumptions made by rustdoc or compiler code paths that normally see `std`.

## Test/Build Signals
- test signal comes from successful compilation and from generated rustdoc/run-make output consumed by neighboring harness files
