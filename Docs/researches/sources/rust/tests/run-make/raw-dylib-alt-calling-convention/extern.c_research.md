# Research: sources/rust/tests/run-make/raw-dylib-alt-calling-convention/extern.c

## Purpose

`sources/rust/tests/run-make/raw-dylib-alt-calling-convention/extern.c` is a native C/C++ fixture used by the `raw-dylib-alt-calling-convention` run-make case, a raw-dylib import/linking test for raw dylib alt calling convention. It supplies native declarations, exported C/C++ symbols, or platform behavior that Rust code links against or calls through FFI.

## Important APIs/Data Structures

- Headers: `stdio.h`, `stdint.h`.
- C/C++ functions or prototypes: `stdcall_fn_1`, `stdcall_fn_2`, `stdcall_fn_3`, `stdcall_fn_4`, `stdcall_fn_5`, `stdcall_fn_6`, `stdcall_fn_7`, `stdcall_fn_8`, `stdcall_fn_9`, `stdcall_fn_10`, `fastcall_fn_1`, `fastcall_fn_2`, `fastcall_fn_3`, `fastcall_fn_4`, `fastcall_fn_5`, `fastcall_fn_6`, `fastcall_fn_7`, `fastcall_fn_8`; plus 12 more.

## Control Flow

The native file is compiled into an object or archive and participates through linker symbol resolution rather than through standalone execution.

## Dependencies

- C/C++ headers: `stdio.h`, `stdint.h`.
- Local same-test siblings include `driver.rs`, `lib.rs`, `output.msvc.txt`, `output.txt`, `rmake.rs`.

## Integration Points

The local `rmake.rs` or a Rust fixture uses this native source in the `raw-dylib-alt-calling-convention` scenario. It bridges Rust code to the system C/C++ toolchain, object/archive generation, or platform linker behavior.

## Risks

- The file's simplicity is intentional; adding symbols or changing linkage can alter archive ordering and duplicate-library behavior.

## Test/Build Signals

- The native toolchain must compile this fixture and link it with the Rust artifacts without unresolved symbols or unexpected archive extraction.
