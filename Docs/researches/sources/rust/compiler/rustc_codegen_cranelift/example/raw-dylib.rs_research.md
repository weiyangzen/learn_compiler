# Research: sources/rust/compiler/rustc_codegen_cranelift/example/raw-dylib.rs

## Purpose

`raw-dylib.rs` tests Windows `#[link(kind = "raw-dylib")]` support for cg_clif.

## Important APIs/Data Structures

Important APIs are the Windows-only `unsafe extern "C"` declaration for `GetModuleFileNameA`, the `#[link(name = "kernel32", kind = "raw-dylib")]` attribute, `CStr::from_bytes_with_nul`, and filename assertions.

## Control Flow

`main` runs only on Windows: it calls `GetModuleFileNameA` for the current executable, reports OS errors on zero return, converts the buffer to a C string, and asserts the executable name ends with `raw-dylib.exe`.

## Dependencies

Dependencies are Windows kernel32, raw-dylib linking, C ABI calls, standard FFI/string APIs, and target-specific executable naming.

## Integration Points

It is part of `BASE_SYSROOT_SUITE` as `aot.raw-dylib`, providing platform-specific linker/codegen coverage.

## Risks

Risks include non-Windows cfg providing no runtime coverage, raw-dylib linker support gaps, executable-name assumptions, and buffer/NUL handling if Windows API behavior changes.

## Test/Build Signals

Signals are successful compile/run on Windows and a passing filename assertion; on non-Windows targets, successful compilation confirms cfg isolation.
