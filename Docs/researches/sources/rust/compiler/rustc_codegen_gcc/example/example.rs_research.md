# Research: sources/rust/compiler/rustc_codegen_gcc/example/example.rs

## Purpose

`example.rs` is a no-core library of small codegen cases built against `mini_core`. It exercises primitive operations, calls, enums, casts, arrays, slices, closures, intrinsics, unsized fields, and by-reference argument handling.

## Important APIs and Data Structures

- Simple functions cover direct and indirect calls, branching, enum matching, constants, and promoted values.
- `BoolOption`, `DebugTuple`, `StrWrapper`, and `Unsized` provide layout and DST cases.
- `IsNotEmpty` manually implements `FnOnce`/`FnMut` with `extern "rust-call"`.
- Unsafe helpers call `copy`, `ctlz_nonzero`, `transmute`, and dereference raw `str` pointers.

## Control Flow

There is no `main`; the test runner compiles this as a library after building `mini_core`. Each function is an independent codegen probe. Calls and closure helpers force generation of call ABI paths, while array/slice and unsized-field helpers force pointer metadata and indexing paths.

## Dependencies

The file depends on `#![no_core]`, `mini_core`, and nightly features `no_core` and `unboxed_closures`. Its intrinsic and trait support comes from `example/mini_core.rs`.

## Integration Points

`mini_tests` compiles this file with `--crate-type lib` after compiling `mini_core`. It is a compact smoke test for backend lowering before full std/sysroot tests run.

## Risks

Because most functions are not run directly, this file primarily catches compile/codegen construction failures rather than all runtime miscompilations. The no-core environment is intentionally incomplete and tied to `mini_core` language items.

## Test and Build Signals

Signals include successful library compilation with the GCC backend. Failures often indicate missing lang items, unsupported intrinsic lowering, ABI handling bugs, or layout issues for slices and unsized types.
