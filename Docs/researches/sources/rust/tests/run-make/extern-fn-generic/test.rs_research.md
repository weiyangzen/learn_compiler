# Research: sources/rust/tests/run-make/extern-fn-generic/test.rs

## Purpose
This Rust binary entry point belongs to the `extern-fn-generic` run-make test and supplies Rust code used to exercise the extern fn generic behavior under the local rmake script. The file has 20 lines and uses an explicit extern ABI. Initial content cues: `extern crate testcrate;`; `extern "C" fn bar<T>(ts: testcrate::TestStruct<T>) -> T {`; `ts.y`

## Important APIs/Data Structures
- function `bar`
- function `call`
- function `main`
- extern crate `testcrate`

## Control Flow
When compiled as a binary, execution starts at `main`. Extern blocks or exported extern functions form the control boundary between Rust and native code. Runtime behavior is checked through panics/assertions embedded in the fixture.

## Dependencies
- crate/item attribute `#[link(name = "test", kind = "static")]`
- Rust extern crate `testcrate`
- attribute `#[link(name = "test", kind = "static")]`

## Integration Points
Listed sibling integration files: `rmake.rs`, `test.c`, `testcrate.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. unsafe code or FFI declarations require exact layout and symbol assumptions.

## Test/Build Signals
The file contains runtime assertions or deliberate failure points; a successful run means those checks matched the expected path under rmake.
