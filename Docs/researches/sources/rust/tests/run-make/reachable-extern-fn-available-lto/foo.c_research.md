# Research: sources/rust/tests/run-make/reachable-extern-fn-available-lto/foo.c

## Purpose

`sources/rust/tests/run-make/reachable-extern-fn-available-lto/foo.c` is a native C/C++ fixture used by the `reachable-extern-fn-available-lto` run-make case, a run-make regression test for reachable extern fn available lto. It supplies native declarations, exported C/C++ symbols, or platform behavior that Rust code links against or calls through FFI.

## Important APIs/Data Structures

- C/C++ functions or prototypes: `foo`, `main`.

## Control Flow

Native execution starts in `main`, sets up data or function pointers, calls Rust-exported functions where declared, and exits nonzero on mismatched values or corrupted pointer metadata.

## Dependencies

- Extern functions are expected from Rust cdylibs/staticlibs or sibling native sources.
- Local same-test siblings include `bar.rs`, `foo.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` or a Rust fixture uses this native source in the `reachable-extern-fn-available-lto` scenario. It bridges Rust code to the system C/C++ toolchain, object/archive generation, or platform linker behavior.

## Risks

- The native declaration must match the Rust or sibling C definition exactly for ABI and linker correctness.

## Test/Build Signals

- The native toolchain must compile this fixture and link it with the Rust artifacts without unresolved symbols or unexpected archive extraction.
