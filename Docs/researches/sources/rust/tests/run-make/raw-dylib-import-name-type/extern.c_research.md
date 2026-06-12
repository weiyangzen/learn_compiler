# Research: sources/rust/tests/run-make/raw-dylib-import-name-type/extern.c

## Purpose

`sources/rust/tests/run-make/raw-dylib-import-name-type/extern.c` is a native C/C++ fixture used by the `raw-dylib-import-name-type` run-make case, a raw-dylib import/linking test for raw dylib import name type. It supplies native declarations, exported C/C++ symbols, or platform behavior that Rust code links against or calls through FFI.

## Important APIs/Data Structures

- Headers: `stdio.h`, `stdint.h`.
- C/C++ functions or prototypes: `LooksLikeAPrivateGlobal`, `cdecl_fn_undecorated`, `cdecl_fn_undecorated2`, `cdecl_fn_noprefix`, `cdecl_fn_decorated`, `stdcall_fn_undecorated`, `stdcall_fn_undecorated2`, `stdcall_fn_noprefix`, `stdcall_fn_decorated`, `fastcall_fn_undecorated`, `fastcall_fn_undecorated2`, `fastcall_fn_noprefix`, `fastcall_fn_decorated`, `print_extern_variable_undecorated`, `print_extern_variable_noprefix`, `print_extern_variable_decorated`, `vectorcall_fn_undecorated`, `vectorcall_fn_undecorated2`; plus 2 more.

## Control Flow

The native file is compiled into an object or archive and participates through linker symbol resolution rather than through standalone execution.

## Dependencies

- C/C++ headers: `stdio.h`, `stdint.h`.
- Local same-test siblings include `driver.rs`, `extern.gnu.def`, `extern.msvc.def`, `output.txt`, `rmake.rs`.

## Integration Points

The local `rmake.rs` or a Rust fixture uses this native source in the `raw-dylib-import-name-type` scenario. It bridges Rust code to the system C/C++ toolchain, object/archive generation, or platform linker behavior.

## Risks

- The native declaration must match the Rust or sibling C definition exactly for ABI and linker correctness.

## Test/Build Signals

- The native toolchain must compile this fixture and link it with the Rust artifacts without unresolved symbols or unexpected archive extraction.
