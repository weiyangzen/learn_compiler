# Research: sources/rust/tests/run-make/return-non-c-like-enum-from-c/test.c

## Purpose

`sources/rust/tests/run-make/return-non-c-like-enum-from-c/test.c` is a native C/C++ fixture used by the `return-non-c-like-enum-from-c` run-make case, a run-make regression test for return non c like enum from c. It supplies native declarations, exported C/C++ symbols, or platform behavior that Rust code links against or calls through FFI.

## Important APIs/Data Structures

- Headers: `stdint.h`.
- Typedefs: `TT_Tag`, `T_Tag`.
- C/C++ functions or prototypes: `tt_new`, `t_new`.

## Control Flow

The native file is compiled into an object or archive and participates through linker symbol resolution rather than through standalone execution.

## Dependencies

- C/C++ headers: `stdint.h`.
- Local same-test siblings include `nonclike.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` or a Rust fixture uses this native source in the `return-non-c-like-enum-from-c` scenario. It bridges Rust code to the system C/C++ toolchain, object/archive generation, or platform linker behavior.

## Risks

- The file's simplicity is intentional; adding symbols or changing linkage can alter archive ordering and duplicate-library behavior.

## Test/Build Signals

- The native toolchain must compile this fixture and link it with the Rust artifacts without unresolved symbols or unexpected archive extraction.
