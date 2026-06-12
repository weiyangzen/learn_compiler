# Research: sources/rust/tests/run-make/raw-dylib-inline-cross-dylib/extern_1.c

## Purpose

`sources/rust/tests/run-make/raw-dylib-inline-cross-dylib/extern_1.c` is a native C/C++ fixture used by the `raw-dylib-inline-cross-dylib` run-make case, a raw-dylib import/linking test for raw dylib inline cross dylib. It supplies native declarations, exported C/C++ symbols, or platform behavior that Rust code links against or calls through FFI.

## Important APIs/Data Structures

- Headers: `stdio.h`.
- C/C++ functions or prototypes: `extern_fn_1`, `extern_fn_2`.

## Control Flow

The native file is compiled into an object or archive and participates through linker symbol resolution rather than through standalone execution.

## Dependencies

- C/C++ headers: `stdio.h`.
- Local same-test siblings include `driver.rs`, `extern_2.c`, `lib.rs`, `lib_wrapper.rs`, `output.txt`, `rmake.rs`.

## Integration Points

The local `rmake.rs` or a Rust fixture uses this native source in the `raw-dylib-inline-cross-dylib` scenario. It bridges Rust code to the system C/C++ toolchain, object/archive generation, or platform linker behavior.

## Risks

- The native declaration must match the Rust or sibling C definition exactly for ABI and linker correctness.

## Test/Build Signals

- The native toolchain must compile this fixture and link it with the Rust artifacts without unresolved symbols or unexpected archive extraction.
