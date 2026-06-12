# Research: sources/rust/tests/run-make/raw-dylib-alt-calling-convention/lib.rs

## Purpose

`sources/rust/tests/run-make/raw-dylib-alt-calling-convention/lib.rs` is a Rust source fixture used by the `raw-dylib-alt-calling-convention` run-make case, a raw-dylib import/linking test for raw dylib alt calling convention. Its job is to provide the Rust crate, executable entry point, exported symbol, or dependency edge that the local `rmake.rs` builds and validates.

## Important APIs/Data Structures

- Crate-level attributes: `feature(abi_vectorcall)`.
- Functions/entry points: `stdcall_fn_1`, `stdcall_fn_2`, `stdcall_fn_3`, `stdcall_fn_4`, `stdcall_fn_5`, `stdcall_fn_6`, `stdcall_fn_7`, `stdcall_fn_8`, `stdcall_fn_9`, `stdcall_fn_10_renamed`, `fastcall_fn_1`, `fastcall_fn_2`, `fastcall_fn_3`, `fastcall_fn_4`, `fastcall_fn_5`, `fastcall_fn_6`, `fastcall_fn_7`, `fastcall_fn_8`; plus 13 more.
- Data/module items: structs `S`, `S2`, `S3`; enums none declared directly; statics none declared directly; modules none declared directly.
- Native link attributes: `name = "extern", kind = "raw-dylib"`, `name = "extern", kind = "raw-dylib"`, `name = "extern", kind = "raw-dylib"`.

## Control Flow

The declared functions are small, deterministic bodies used by dependent crates or the harness. Their calls create symbol references that must survive crate-type, LTO, or linker-mode changes.

## Dependencies

- Native libraries requested through `#[link]`: `name = "extern", kind = "raw-dylib"`, `name = "extern", kind = "raw-dylib"`, `name = "extern", kind = "raw-dylib"`.
- Local same-test siblings include `driver.rs`, `extern.c`, `output.msvc.txt`, `output.txt`, `rmake.rs`.

## Integration Points

The local `rmake.rs` compiles this fixture as part of `raw-dylib-alt-calling-convention`. It provides a minimal crate body, so changes here affect crate resolution, symbol visibility, artifact naming, or runtime validation for that case.

## Risks

- Unsafe pointer or ABI operations rely on exact representation and calling-convention behavior.
- Unstable or low-level codegen features can be target-dependent and sensitive to backend changes.

## Test/Build Signals

- Successful compilation and expected crate resolution are the main signals.
