# Research: sources/rust/tests/run-make/redundant-libs/baz.c

## Purpose

`sources/rust/tests/run-make/redundant-libs/baz.c` is a native C/C++ fixture used by the `redundant-libs` run-make case, a run-make regression test for redundant libs. It supplies native declarations, exported C/C++ symbols, or platform behavior that Rust code links against or calls through FFI.

## Important APIs/Data Structures

- C/C++ functions or prototypes: `foo1`, `foo2`, `baz`.

## Control Flow

The native file is compiled into an object or archive and participates through linker symbol resolution rather than through standalone execution.

## Dependencies

- Extern functions are expected from Rust cdylibs/staticlibs or sibling native sources.
- Local same-test siblings include `bar.c`, `foo.c`, `main.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` or a Rust fixture uses this native source in the `redundant-libs` scenario. It bridges Rust code to the system C/C++ toolchain, object/archive generation, or platform linker behavior.

## Risks

- The native declaration must match the Rust or sibling C definition exactly for ABI and linker correctness.

## Test/Build Signals

- The native toolchain must compile this fixture and link it with the Rust artifacts without unresolved symbols or unexpected archive extraction.
