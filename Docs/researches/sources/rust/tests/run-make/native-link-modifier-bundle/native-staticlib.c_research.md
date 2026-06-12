# Research: sources/rust/tests/run-make/native-link-modifier-bundle/native-staticlib.c

## Purpose

`sources/rust/tests/run-make/native-link-modifier-bundle/native-staticlib.c` is a native C/C++ fixture used by the `native-link-modifier-bundle` run-make case, a native-library linking modifier test for native link modifier bundle. It supplies native declarations, exported C/C++ symbols, or platform behavior that Rust code links against or calls through FFI.

## Important APIs/Data Structures

- C/C++ functions or prototypes: `native_func`.

## Control Flow

The native file is compiled into an object or archive and participates through linker symbol resolution rather than through standalone execution.

## Dependencies

- Local same-test siblings include `bundled.rs`, `cdylib-bundled.rs`, `cdylib-non-bundled.rs`, `non-bundled.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` or a Rust fixture uses this native source in the `native-link-modifier-bundle` scenario. It bridges Rust code to the system C/C++ toolchain, object/archive generation, or platform linker behavior.

## Risks

- The file's simplicity is intentional; adding symbols or changing linkage can alter archive ordering and duplicate-library behavior.

## Test/Build Signals

- The native toolchain must compile this fixture and link it with the Rust artifacts without unresolved symbols or unexpected archive extraction.
