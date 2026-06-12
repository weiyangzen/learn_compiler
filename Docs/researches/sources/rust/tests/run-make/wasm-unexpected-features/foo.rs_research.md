# Research: sources/rust/tests/run-make/wasm-unexpected-features/foo.rs

## Purpose
- Support source for the run-make `wasm-unexpected-features` test, compiled or inspected by the local `rmake.rs` driver.
- Scope note: this report is based only on the listed source file `sources/rust/tests/run-make/wasm-unexpected-features/foo.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 33 source lines.

## Important APIs/Data Structures
- `fn __rust_alloc`
- `fn __rust_alloc_error_handler`
- `fn __rdl_alloc_error_handler`
- `static mut`
- `fn init`
- `extern crate minicore`

## Control Flow
- The surrounding harness compiles this file; any `main`, exported item, or library item supplies observable behavior for the test.

## Dependencies
- `use minicore::*;`
- `extern crate minicore;`
- attribute `#[no_core]`
- attribute `#[crate_type = "cdylib"]`
- attribute `#[feature(no_core, lang_items, allocator_internals, rustc_attrs)]`
- attribute `#[allow(internal_features)]`

## Integration Points
- Integrated through compiletest run-make directory `sources/rust/tests/run-make/wasm-unexpected-features`.
- Referenced by the sibling `rmake.rs` driver or by compiler arguments in this test directory.
- path category `run-make`
- path category `wasm-unexpected-features`

## Risks
- Wasm assertions are sensitive to target features, linker defaults, exported/imported symbol naming, and LLVM tool output formatting.
- Uses unstable features, so compiler gate or rendering changes may alter expected output.
- Unsafe or foreign-interface constructs make signatures and generated docs sensitive to ABI and safety rendering rules.

## Test/Build Signals
- test signal comes from successful compilation and from generated rustdoc/run-make output consumed by neighboring harness files
