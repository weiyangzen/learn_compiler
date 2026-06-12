# Research: sources/rust/compiler/rustc_codegen_gcc/tests/compile/global_asm_nul_byte.rs

## Purpose

`global_asm_nul_byte.rs` is a rustc_codegen_gcc compile-only fixture focused on diagnosing `global_asm!` templates containing a NUL byte. It is intended to prove the GCC backend accepts or rejects a narrow source construct with the same front-end behavior expected by rustc.

## Important APIs/Data Structures

The file is a library crate using `std::arch::global_asm` with a single `"\0"` template. Its header expects the same `asm contains a NUL byte` error as inline assembly.

## Control Flow

The global assembly item is validated during compilation before backend object emission. The harness checks that compilation fails with the expected diagnostic.

## Dependencies

The file depends on the Rust standard/core surface named in the snippet and on the `lang_tester` harness extracting the leading `// Compiler:` metadata. It has no local module dependencies beyond the declarations in the file.

## Integration Points

The fixture is discovered by the GCC backend compile-test runner under `tests/compile`. Its comments provide expected compiler status or stderr snippets, and the source exercises backend lowering without requiring a runtime execution step.

## Risks

A missed diagnostic can leak NUL-containing strings to libgccjit or the assembler, where truncation or target-specific errors would obscure the source-level problem.

## Test/Build Signals

A useful signal is that the file is selected by the compile harness and that the emitted status/stderr matches the header. Regressions usually appear as unexpected successful compilation, missing diagnostics, or backend ICEs while lowering the construct.
