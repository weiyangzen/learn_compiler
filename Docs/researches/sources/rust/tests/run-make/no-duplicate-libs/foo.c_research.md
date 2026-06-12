# Research: sources/rust/tests/run-make/no-duplicate-libs/foo.c

## Purpose

`sources/rust/tests/run-make/no-duplicate-libs/foo.c` is a native C/C++ fixture used by the `no-duplicate-libs` run-make case, a negative or edge-case compiler behavior test for no duplicate libs. It supplies native declarations, exported C/C++ symbols, or platform behavior that Rust code links against or calls through FFI.

## Important APIs/Data Structures

- C/C++ functions or prototypes: `foo`.

## Control Flow

The native functions provide simple call targets or dependency chains; the linker must preserve their order and availability for Rust or C callers.

## Dependencies

- Local same-test siblings include `bar.c`, `main.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` or a Rust fixture uses this native source in the `no-duplicate-libs` scenario. It bridges Rust code to the system C/C++ toolchain, object/archive generation, or platform linker behavior.

## Risks

- The file's simplicity is intentional; adding symbols or changing linkage can alter archive ordering and duplicate-library behavior.

## Test/Build Signals

- The native toolchain must compile this fixture and link it with the Rust artifacts without unresolved symbols or unexpected archive extraction.
