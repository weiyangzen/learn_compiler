# Research: sources/rustc_codegen_gcc/tests/compile/asm_nul_byte.rs

## Purpose

This negative compile fixture checks that inline `asm!` containing a NUL byte is rejected instead of being passed through to the assembler or libgccjit.

## Important APIs and Data Structures

The important API is `std::arch::asm` with the literal `"\0"`. The header encodes an expected compiler error containing `asm contains a NUL byte`.

## Control Flow

`main` enters an unsafe block and expands a single inline assembly statement. The expected path is compile-time validation failure before executable code is produced.

## Dependencies

These compile fixtures depend on rustc, the GCC backend under test, and the language/library features imported in the file. They are orchestrated by the lang-test harness rather than by Cargo manifests.

## Integration Points

The file integrates with `tests/lang_tests.rs` compile-mode discovery, which extracts the leading `// Compiler:` block as expected diagnostics and invokes rustc with `-Zcodegen-backend`.

## Risks

The risk is accepting embedded NUL bytes and truncating assembly text at the C string boundary, or changing diagnostics so the harness no longer recognizes the intended error.

## Test and Build Signals

The build signal is a compiler failure with the expected NUL-byte error in compile-mode tests.
