# Research: sources/rust/compiler/rustc_codegen_gcc/tests/compile/asm_nul_byte.rs

## Purpose

`asm_nul_byte.rs` is a rustc_codegen_gcc compile-only fixture focused on diagnosing inline `asm!` templates containing a NUL byte. It is intended to prove the GCC backend accepts or rejects a narrow source construct with the same front-end behavior expected by rustc.

## Important APIs/Data Structures

The file uses `std::arch::asm` in `main` with the literal `"\0"`. The header declares expected compiler error text: `asm contains a NUL byte`.

## Control Flow

The harness compiles the file only. The unsafe block reaches inline assembly validation before code emission and should stop with the expected diagnostic.

## Dependencies

The file depends on the Rust standard/core surface named in the snippet and on the `lang_tester` harness extracting the leading `// Compiler:` metadata. It has no local module dependencies beyond the declarations in the file.

## Integration Points

The fixture is discovered by the GCC backend compile-test runner under `tests/compile`. Its comments provide expected compiler status or stderr snippets, and the source exercises backend lowering without requiring a runtime execution step.

## Risks

If NUL bytes are not rejected before GCC assembly emission, the backend may produce truncated assembly strings or confusing assembler failures instead of rustc's intended diagnostic.

## Test/Build Signals

A useful signal is that the file is selected by the compile harness and that the emitted status/stderr matches the header. Regressions usually appear as unexpected successful compilation, missing diagnostics, or backend ICEs while lowering the construct.
