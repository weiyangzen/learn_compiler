# Research: sources/rust/tests/run-make/mte-ffi/bar_function.c

## Purpose

`sources/rust/tests/run-make/mte-ffi/bar_function.c` is a native C/C++ fixture used by the `mte-ffi` run-make case, a AArch64 memory-tagging FFI preservation test. It supplies native declarations, exported C/C++ symbols, or platform behavior that Rust code links against or calls through FFI.

## Important APIs/Data Structures

- Headers: `stdio.h`, `stdlib.h`, `stdint.h`, `bar.h`.
- C/C++ functions or prototypes: `void`, `foo`, `bar`, `main`.

## Control Flow

Native execution starts in `main`, sets up data or function pointers, calls Rust-exported functions where declared, and exits nonzero on mismatched values or corrupted pointer metadata.

## Dependencies

- C/C++ headers: `stdio.h`, `stdlib.h`, `stdint.h`, `bar.h`.
- Extern functions are expected from Rust cdylibs/staticlibs or sibling native sources.
- Platform dependencies include Linux memory-management, auxiliary-vector, and tagged-address APIs.
- Local same-test siblings include `bar.h`, `bar_float.c`, `bar_int.c`, `bar_string.c`, `foo_float.rs`, `foo_function.rs`, `foo_int.rs`, `foo_string.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` or a Rust fixture uses this native source in the `mte-ffi` scenario. It bridges Rust code to the system C/C++ toolchain, object/archive generation, or platform linker behavior.

## Risks

- Pointer tagging, inline assembly, and OS allocation flags are architecture- and kernel-dependent.
- The native declaration must match the Rust or sibling C definition exactly for ABI and linker correctness.

## Test/Build Signals

- The native toolchain must compile this fixture and link it with the Rust artifacts without unresolved symbols or unexpected archive extraction.
- Runtime checks return failure or print diagnostics if the FFI/linking invariant is violated.
