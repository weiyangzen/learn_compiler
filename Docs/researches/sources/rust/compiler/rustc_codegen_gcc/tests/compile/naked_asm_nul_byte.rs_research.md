# Research: sources/rust/compiler/rustc_codegen_gcc/tests/compile/naked_asm_nul_byte.rs

## Purpose

`naked_asm_nul_byte.rs` is a rustc_codegen_gcc compile-only fixture focused on diagnosing NUL bytes in `naked_asm!` bodies. It is intended to prove the GCC backend accepts or rejects a narrow source construct with the same front-end behavior expected by rustc.

## Important APIs/Data Structures

The test uses the nightly naked-function surface and `std::arch::naked_asm` with a `"\0"` template, expecting an `asm contains a NUL byte` compiler error.

## Control Flow

The compiler validates the naked assembly body while compiling the function item. The test should fail before backend emission of function assembly.

## Dependencies

The file depends on the Rust standard/core surface named in the snippet and on the `lang_tester` harness extracting the leading `// Compiler:` metadata. It has no local module dependencies beyond the declarations in the file.

## Integration Points

The fixture is discovered by the GCC backend compile-test runner under `tests/compile`. Its comments provide expected compiler status or stderr snippets, and the source exercises backend lowering without requiring a runtime execution step.

## Risks

Naked assembly has fewer compiler-generated prologue/epilogue safeguards, so passing malformed strings through would produce especially opaque target assembler failures.

## Test/Build Signals

A useful signal is that the file is selected by the compile harness and that the emitted status/stderr matches the header. Regressions usually appear as unexpected successful compilation, missing diagnostics, or backend ICEs while lowering the construct.
