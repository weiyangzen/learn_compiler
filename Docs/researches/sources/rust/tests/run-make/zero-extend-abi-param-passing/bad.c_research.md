# Research: sources/rust/tests/run-make/zero-extend-abi-param-passing/bad.c

## Purpose
- Support source for the run-make `zero-extend-abi-param-passing` test, compiled or inspected by the local `rmake.rs` driver.
- Scope note: this report is based only on the listed source file `sources/rust/tests/run-make/zero-extend-abi-param-passing/bad.c`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 24 source lines.

## Important APIs/Data Structures
- include `<stdlib.h>`
- include `<stdint.h>`
- include `<stdio.h>`
- C function `c_read_value`

## Control Flow
- The surrounding harness compiles this file; any `main`, exported item, or library item supplies observable behavior for the test.

## Dependencies
- include `<stdlib.h>`
- include `<stdint.h>`
- include `<stdio.h>`
- C function `c_read_value`

## Integration Points
- Integrated through compiletest run-make directory `sources/rust/tests/run-make/zero-extend-abi-param-passing`.
- Referenced by the sibling `rmake.rs` driver or by compiler arguments in this test directory.
- path category `run-make`
- path category `zero-extend-abi-param-passing`

## Risks
- Primary risk is fixture drift: small source changes can invalidate narrowly targeted rustdoc or run-make expectations.

## Test/Build Signals
- test signal comes from successful compilation and from generated rustdoc/run-make output consumed by neighboring harness files
