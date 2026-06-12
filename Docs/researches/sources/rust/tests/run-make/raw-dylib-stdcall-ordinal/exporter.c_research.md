# Research: sources/rust/tests/run-make/raw-dylib-stdcall-ordinal/exporter.c

## Purpose

`sources/rust/tests/run-make/raw-dylib-stdcall-ordinal/exporter.c` is a native C/C++ fixture used by the `raw-dylib-stdcall-ordinal` run-make case, a raw-dylib import/linking test for raw dylib stdcall ordinal. It supplies native declarations, exported C/C++ symbols, or platform behavior that Rust code links against or calls through FFI.

## Important APIs/Data Structures

- Headers: `stdio.h`.
- C/C++ functions or prototypes: `exported_function_stdcall`, `exported_function_fastcall`.

## Control Flow

The native file is compiled into an object or archive and participates through linker symbol resolution rather than through standalone execution.

## Dependencies

- C/C++ headers: `stdio.h`.
- Local same-test siblings include `driver.rs`, `expected_output.txt`, `exporter-gnu.def`, `exporter-msvc.def`, `lib.rs`, `rmake.rs`.

## Integration Points

The local `rmake.rs` or a Rust fixture uses this native source in the `raw-dylib-stdcall-ordinal` scenario. It bridges Rust code to the system C/C++ toolchain, object/archive generation, or platform linker behavior.

## Risks

- The file's simplicity is intentional; adding symbols or changing linkage can alter archive ordering and duplicate-library behavior.

## Test/Build Signals

- The native toolchain must compile this fixture and link it with the Rust artifacts without unresolved symbols or unexpected archive extraction.
