# Research: sources/rustc_codegen_gcc/tests/compile/log.rs

## Purpose

This compile fixture checks simple extern function calls with raw integer pointer/length arguments.

## Important APIs and Data Structures

Important items are the `extern "C" fn log(u32, u32)` declaration, a string literal, `as_ptr`, `len`, and casts to `u32`.

## Control Flow

`main` creates `"Hello, world!"`, casts the pointer and length, and calls the foreign `log` function in unsafe code.

## Dependencies

These compile fixtures depend on rustc, the GCC backend under test, and the language/library features imported in the file. They are orchestrated by the lang-test harness rather than by Cargo manifests.

## Integration Points

The file integrates with `tests/lang_tests.rs` compile-mode discovery, which extracts the leading `// Compiler:` block as expected diagnostics and invokes rustc with `-Zcodegen-backend`.

## Risks

The risk is pointer/integer cast or extern call ABI lowering failure, especially on targets where pointer width is not naturally `u32`.

## Test and Build Signals

The signal is successful compile-mode codegen of the extern call.
