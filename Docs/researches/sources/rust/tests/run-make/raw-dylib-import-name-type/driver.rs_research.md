# Research: sources/rust/tests/run-make/raw-dylib-import-name-type/driver.rs

## Purpose

`sources/rust/tests/run-make/raw-dylib-import-name-type/driver.rs` is a Rust executable fixture used by the `raw-dylib-import-name-type` run-make case, a raw-dylib import/linking test for raw dylib import name type. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Crate-level attributes: `feature(abi_vectorcall)`.
- Functions/entry points: `LooksLikeAPrivateGlobal`, `cdecl_fn_undecorated`, `cdecl_fn_undecorated_renamed`, `cdecl_fn_noprefix`, `cdecl_fn_decorated`, `stdcall_fn_undecorated`, `stdcall_fn_undecorated_renamed`, `stdcall_fn_noprefix`, `stdcall_fn_decorated`, `fastcall_fn_undecorated`, `fastcall_fn_undecorated_renamed`, `fastcall_fn_noprefix`, `fastcall_fn_decorated`, `vectorcall_fn_undecorated`, `vectorcall_fn_undecorated_renamed`, `vectorcall_fn_noprefix`, `vectorcall_fn_decorated`, `print_extern_variable_undecorated`; plus 3 more.
- Data/module items: structs none declared directly; enums none declared directly; statics `mut`, `mut`, `mut`; modules none declared directly.
- Native link attributes: `name = "extern", kind = "raw-dylib", import_name_type = "undecorated"`, `name = "extern", kind = "raw-dylib", import_name_type = "noprefix"`, `name = "extern", kind = "raw-dylib", import_name_type = "decorated"`, `name = "extern", kind = "raw-dylib", import_name_type = "undecorated"`, `name = "extern", kind = "raw-dylib", import_name_type = "noprefix"`, `name = "extern", kind = "raw-dylib", import_name_type = "decorated"`, `name = "extern", kind = "raw-dylib", import_name_type = "undecorated"`, `name = "extern", kind = "raw-dylib", import_name_type = "noprefix"`, `name = "extern", kind = "raw-dylib", import_name_type = "decorated"`, `name = "extern", kind = "raw-dylib", import_name_type = "undecorated"`; plus 3 more.
- Key macros: `println!`.

## Control Flow

Execution starts in `main`; it either performs a minimal no-op body for link/output validation or calls local/extern functions so the harness can prove the expected dependency was selected and linked.

## Dependencies

- Native libraries requested through `#[link]`: `name = "extern", kind = "raw-dylib", import_name_type = "undecorated"`, `name = "extern", kind = "raw-dylib", import_name_type = "noprefix"`, `name = "extern", kind = "raw-dylib", import_name_type = "decorated"`, `name = "extern", kind = "raw-dylib", import_name_type = "undecorated"`, `name = "extern", kind = "raw-dylib", import_name_type = "noprefix"`, `name = "extern", kind = "raw-dylib", import_name_type = "decorated"`, `name = "extern", kind = "raw-dylib", import_name_type = "undecorated"`, `name = "extern", kind = "raw-dylib", import_name_type = "noprefix"`, `name = "extern", kind = "raw-dylib", import_name_type = "decorated"`, `name = "extern", kind = "raw-dylib", import_name_type = "undecorated"`; plus 3 more.
- C ABI symbols must be provided by sibling native fixtures or by the platform linker/runtime.
- Local same-test siblings include `extern.c`, `extern.gnu.def`, `extern.msvc.def`, `output.txt`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `raw-dylib-import-name-type`. It uses the C ABI, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Unsafe pointer or ABI operations rely on exact representation and calling-convention behavior.
- Exported symbol names and ABI signatures must stay aligned with native fixtures and linker expectations.
- Unstable or low-level codegen features can be target-dependent and sensitive to backend changes.

## Test/Build Signals

- The fixture should compile as an executable when selected by `rmake.rs`; runtime success is meaningful if the harness runs it.
- Native symbol inspection or successful FFI linkage/execution confirms the ABI contract.
