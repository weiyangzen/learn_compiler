# Research: sources/rust/tests/run-make/redundant-libs/bar.c

## Purpose

`sources/rust/tests/run-make/redundant-libs/bar.c` is a native C/C++ fixture used by the `redundant-libs` run-make case, a run-make regression test for redundant libs. It supplies native declarations, exported C/C++ symbols, or platform behavior that Rust code links against or calls through FFI.

## Important APIs/Data Structures

- C/C++ functions or prototypes: `bar`.

## Control Flow

The native functions provide simple call targets or dependency chains; the linker must preserve their order and availability for Rust or C callers.

## Dependencies

- Local same-test siblings include `baz.c`, `foo.c`, `main.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` or a Rust fixture uses this native source in the `redundant-libs` scenario. It bridges Rust code to the system C/C++ toolchain, object/archive generation, or platform linker behavior.

## Risks

- The file's simplicity is intentional; adding symbols or changing linkage can alter archive ordering and duplicate-library behavior.

## Test/Build Signals

- The native toolchain must compile this fixture and link it with the Rust artifacts without unresolved symbols or unexpected archive extraction.
