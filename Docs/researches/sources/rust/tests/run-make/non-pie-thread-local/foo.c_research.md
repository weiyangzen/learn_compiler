# Research: sources/rust/tests/run-make/non-pie-thread-local/foo.c

## Purpose

`sources/rust/tests/run-make/non-pie-thread-local/foo.c` is a native C/C++ fixture used by the `non-pie-thread-local` run-make case, a run-make regression test for non pie thread local. It supplies native declarations, exported C/C++ symbols, or platform behavior that Rust code links against or calls through FFI.

## Important APIs/Data Structures

- C/C++ functions or prototypes: `foo`, `main`.

## Control Flow

Native execution starts in `main`, sets up data or function pointers, calls Rust-exported functions where declared, and exits nonzero on mismatched values or corrupted pointer metadata.

## Dependencies

- Local same-test siblings include `foo.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` or a Rust fixture uses this native source in the `non-pie-thread-local` scenario. It bridges Rust code to the system C/C++ toolchain, object/archive generation, or platform linker behavior.

## Risks

- The file's simplicity is intentional; adding symbols or changing linkage can alter archive ordering and duplicate-library behavior.

## Test/Build Signals

- The native toolchain must compile this fixture and link it with the Rust artifacts without unresolved symbols or unexpected archive extraction.
