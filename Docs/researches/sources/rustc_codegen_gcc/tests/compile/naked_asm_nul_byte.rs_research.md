# Research: sources/rustc_codegen_gcc/tests/compile/naked_asm_nul_byte.rs

## Purpose

This negative compile fixture checks that naked assembly also rejects NUL bytes.

## Important APIs and Data Structures

Important APIs are `#[unsafe(naked)]`, `extern "C" fn`, `std::arch::naked_asm`, and the literal `"\0"`.

## Control Flow

The naked function body contains only `naked_asm!("\0")`; compilation should fail during assembly validation.

## Dependencies

These compile fixtures depend on rustc, the GCC backend under test, and the language/library features imported in the file. They are orchestrated by the lang-test harness rather than by Cargo manifests.

## Integration Points

The file integrates with `tests/lang_tests.rs` compile-mode discovery, which extracts the leading `// Compiler:` block as expected diagnostics and invokes rustc with `-Zcodegen-backend`.

## Risks

The risk is a special naked-asm path bypassing the NUL-byte checks used by inline and global assembly.

## Test and Build Signals

The signal is a compiler failure with the expected NUL-byte diagnostic.
