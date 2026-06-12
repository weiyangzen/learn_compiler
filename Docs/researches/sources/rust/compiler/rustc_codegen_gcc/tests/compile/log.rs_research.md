# Research: sources/rust/compiler/rustc_codegen_gcc/tests/compile/log.rs

## Purpose

`log.rs` is a rustc_codegen_gcc compile-only fixture focused on lowering a simple extern call with pointer and length arguments cast to `u32`. It is intended to prove the GCC backend accepts or rejects a narrow source construct with the same front-end behavior expected by rustc.

## Important APIs/Data Structures

The file declares `extern "C" fn log(message_data: u32, message_size: u32)` and calls it from `main` using a string's pointer and length.

## Control Flow

Compilation verifies pointer-to-integer casts and extern call lowering. There is no runtime contract in this fixture, so success is the important outcome.

## Dependencies

The file depends on the Rust standard/core surface named in the snippet and on the `lang_tester` harness extracting the leading `// Compiler:` metadata. It has no local module dependencies beyond the declarations in the file.

## Integration Points

The fixture is discovered by the GCC backend compile-test runner under `tests/compile`. Its comments provide expected compiler status or stderr snippets, and the source exercises backend lowering without requiring a runtime execution step.

## Risks

The pointer cast to `u32` is target-width sensitive. On non-32-bit targets this is intentionally a low-level compile fixture rather than a portable runtime assertion.

## Test/Build Signals

A useful signal is that the file is selected by the compile harness and that the emitted status/stderr matches the header. Regressions usually appear as unexpected successful compilation, missing diagnostics, or backend ICEs while lowering the construct.
