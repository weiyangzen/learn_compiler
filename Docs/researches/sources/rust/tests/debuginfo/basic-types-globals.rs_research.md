# Research: sources/rust/tests/debuginfo/basic-types-globals.rs

## Purpose
- Debuginfo test that checks debugger-visible names, values, stepping, type metadata, or cross-crate debug information.
- Source has 108 lines and lives in `sources/rust/tests/debuginfo`.
- Detected 69 compiletest directive lines.
- Extracted 17 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `main`: function declared as `fn main()`.
- `_zzz`: function declared as `fn _zzz()`.
- `mut`: compile-time/global item declared as `static mut B: bool = false;`.
- `mut`: compile-time/global item declared as `static mut I: isize = -1;`.
- `mut`: compile-time/global item declared as `static mut C: char = 'a';`.
- `mut`: compile-time/global item declared as `static mut I8: i8 = 68;`.
- `mut`: compile-time/global item declared as `static mut I16: i16 = -16;`.
- `mut`: compile-time/global item declared as `static mut I32: i32 = -32;`.
- `mut`: compile-time/global item declared as `static mut I64: i64 = -64;`.
- `mut`: compile-time/global item declared as `static mut U: usize = 1;`.
- `mut`: compile-time/global item declared as `static mut U8: u8 = 100;`.
- `mut`: compile-time/global item declared as `static mut U16: u16 = 16;`.
- Additional declarations are present; the report samples the first 12 of 17 extracted declarations.

## Control Flow
- Execution enters `main` and then drives the local helper calls or language construct under test.
- Unsafe operations are intentionally present and make backend lowering or validity assumptions part of the test surface.

## Dependencies
- `//@ compile-flags:-g`
- `//@ [lto] compile-flags:-C lto`
- `//@ ignore-backends: gcc`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.
- Debuginfo tests integrate with debugger command scripts and platform-specific debugger runners.

## Risks
- Unsafe code or inline assembly can depend on target-specific validity and backend details.
- Debugger tests can vary across GDB, LLDB, CDB, platform ABIs, and debug-info version support.

## Test/Build Signals
- Directives: //@ revisions: lto no-lto; //@ compile-flags:-g; //@ [lto] compile-flags:-C lto; //@ [lto] no-prefer-dynamic; //@ ignore-backends: gcc.
- Unstable feature gates are present, so the fixture expects a nightly/internal compiler test environment.

## Local Notes
- Representative directives: //@ revisions: lto no-lto; //@ compile-flags:-g; //@ disable-gdb-pretty-printers; //@ [lto] compile-flags:-C lto; //@ [lto] no-prefer-dynamic.
