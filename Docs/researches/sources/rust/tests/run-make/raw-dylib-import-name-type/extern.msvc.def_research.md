# Research: sources/rust/tests/run-make/raw-dylib-import-name-type/extern.msvc.def

## Purpose

`sources/rust/tests/run-make/raw-dylib-import-name-type/extern.msvc.def` is a linker module-definition fixture for the `raw-dylib-import-name-type` run-make case. It names DLL exports so the harness can validate raw or MSVC-style native linking behavior.

## Important APIs/Data Structures

- Module definition entries export `LooksLikeAPrivateGlobal`, `cdecl_fn_undecorated`, `cdecl_fn_undecorated2`, `cdecl_fn_noprefix`, `cdecl_fn_decorated`, `stdcall_fn_undecorated`, `stdcall_fn_undecorated2`, `_stdcall_fn_decorated@4`, `fastcall_fn_undecorated`, `fastcall_fn_undecorated2`, `@fastcall_fn_decorated@4`, `vectorcall_fn_undecorated`, `vectorcall_fn_undecorated2`, `vectorcall_fn_decorated@@4`, `vectorcall_fn_noprefix@@4`, `;MSVC doesn't seem to recognize the "no prefix" syntax.`, `stdcall_fn_noprefix@4=_stdcall_fn_noprefix@4`, `fastcall_fn_noprefix@4=@fastcall_fn_noprefix@4`, `;Variables are never decorated`, `extern_variable_undecorated`; plus 2 more and may include a `LIBRARY` declaration used by the platform linker.

## Control Flow

The linker consumes the file declaratively: the `LIBRARY` and `EXPORTS` sections decide which DLL symbols are made visible to later Rust or native links.

## Dependencies

- Depends on the MSVC/GNU-style linker understanding module-definition export syntax.
- Local same-test siblings include `driver.rs`, `extern.c`, `extern.gnu.def`, `output.txt`, `rmake.rs`.

## Integration Points

The local linker invocation in `raw-dylib-import-name-type` consumes this definition file to establish exported names for the DLL/import-library side of the test.

## Risks

- Export names, ordinals, and decoration are linker-contract details; changing them can make the test fail before Rust behavior is reached.

## Test/Build Signals

- A successful DLL/import-library link with the declared exports confirms the definition file is accepted and the expected symbols are visible.
