# Research: sources/rustc_codegen_gcc/tests/compile/global_asm_nul_byte.rs

## Purpose

This negative compile fixture checks that `global_asm!` rejects embedded NUL bytes at compile time.

## Important APIs and Data Structures

The important API is `std::arch::global_asm` with the literal `"\0"`; the file is a `lib` crate and expects the NUL-byte diagnostic.

## Control Flow

Compilation expands the top-level global assembly item and should fail before generating an object.

## Dependencies

These compile fixtures depend on rustc, the GCC backend under test, and the language/library features imported in the file. They are orchestrated by the lang-test harness rather than by Cargo manifests.

## Integration Points

The file integrates with `tests/lang_tests.rs` compile-mode discovery, which extracts the leading `// Compiler:` block as expected diagnostics and invokes rustc with `-Zcodegen-backend`.

## Risks

The risk is global assembly taking a different validation path from inline asm and allowing truncated strings into backend codegen.

## Test and Build Signals

The build signal is a compiler error matching `asm contains a NUL byte`.
