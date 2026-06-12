# Research: sources/rust/tests/run-make/msvc-wholearchive/c.c

## Purpose

`sources/rust/tests/run-make/msvc-wholearchive/c.c` is a native C/C++ fixture used by the `msvc-wholearchive` run-make case, a MSVC-specific linker regression test for msvc wholearchive. It supplies native declarations, exported C/C++ symbols, or platform behavior that Rust code links against or calls through FFI.

## Important APIs/Data Structures

- The native file has no active symbols and acts as an object/linker placeholder.

## Control Flow

The native file is compiled into an object or archive and participates through linker symbol resolution rather than through standalone execution.

## Dependencies

- Local same-test siblings include `dll.def`, `rmake.rs`, `static.rs`.

## Integration Points

The local `rmake.rs` or a Rust fixture uses this native source in the `msvc-wholearchive` scenario. It bridges Rust code to the system C/C++ toolchain, object/archive generation, or platform linker behavior.

## Risks

- The file's simplicity is intentional; adding symbols or changing linkage can alter archive ordering and duplicate-library behavior.

## Test/Build Signals

- The native toolchain must compile this fixture and link it with the Rust artifacts without unresolved symbols or unexpected archive extraction.
