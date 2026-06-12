# Research: sources/rust/tests/run-make/foreign-exceptions/foo.rs

## Purpose
This Rust binary entry point belongs to the `foreign-exceptions` run-make test and supplies Rust code used to exercise the foreign exceptions behavior under the local rmake script. The file has 57 lines and exports stable symbol names, uses an explicit extern ABI, touches dependency-file output. Initial content cues: `use std::panic::{AssertUnwindSafe, catch_unwind};`; `struct DropCheck<'a>(&'a mut bool);`; `impl<'a> Drop for DropCheck<'a> {`

## Important APIs/Data Structures
- function `drop`
- function `test_cxx_exception`
- function `cxx_catch_callback`
- function `rust_catch_callback`
- function `test_rust_panic`
- function `callback`
- function `main`
- struct `DropCheck`
- impl `Drop for DropCheck<'a>`

## Control Flow
When compiled as a binary, execution starts at `main`. Extern blocks or exported extern functions form the control boundary between Rust and native code. Runtime behavior is checked through panics/assertions embedded in the fixture.

## Dependencies
- Rust `use std::panic::{AssertUnwindSafe, catch_unwind}`
- attribute `#[no_mangle]`
- run-make helper/tool `run`

## Integration Points
Listed sibling integration files: `foo.cpp`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. unsafe code or FFI declarations require exact layout and symbol assumptions.

## Test/Build Signals
The file contains runtime assertions or deliberate failure points; a successful run means those checks matched the expected path under rmake.
