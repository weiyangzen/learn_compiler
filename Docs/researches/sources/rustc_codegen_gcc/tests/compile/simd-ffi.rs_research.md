# Research: sources/rustc_codegen_gcc/tests/compile/simd-ffi.rs

## Purpose

This no-core compile fixture checks SIMD FFI and LLVM intrinsic declarations without requiring a cross-compiled standard library.

## Important APIs and Data Structures

Important items are `#[repr(simd)]` vector structs `f32x4` and `i32x4`, `link_llvm_intrinsics`, platform-specific LLVM intrinsic names, custom lang items for `Sized`/`Copy`, and builtin macro stubs.

## Control Flow

`foo` calls the vector square-root intrinsic and `bar` calls an integer vector intrinsic selected by target cfg. The rest of the file supplies minimal no-core language support.

## Dependencies

These compile fixtures depend on rustc, the GCC backend under test, and the language/library features imported in the file. They are orchestrated by the lang-test harness rather than by Cargo manifests.

## Integration Points

The file integrates with `tests/lang_tests.rs` compile-mode discovery, which extracts the leading `// Compiler:` block as expected diagnostics and invokes rustc with `-Zcodegen-backend`.

## Risks

The risk is mismatched SIMD ABI, failure to lower vector extern calls, or missing no-core lang item compatibility.

## Test and Build Signals

The signal is successful compile-mode codegen across targets, with this file excluded for some m68k paths by the harness.
