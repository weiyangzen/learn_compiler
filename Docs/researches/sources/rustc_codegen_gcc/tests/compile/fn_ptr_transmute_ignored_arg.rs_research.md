# Research: sources/rustc_codegen_gcc/tests/compile/fn_ptr_transmute_ignored_arg.rs

## Purpose

This regression fixture covers transmuting an extern C function pointer to a Rust function pointer whose first parameter is `()`, making sure ignored arguments do not corrupt ABI lowering.

## Important APIs and Data Structures

Important APIs are `std::mem::transmute`, `extern "C" fn third`, `#[unsafe(no_mangle)]`, and a Rust `fn((), usize, usize)` function pointer type.

## Control Flow

`third` transmutes its own function pointer and calls the result with a unit first argument plus two integer arguments.

## Dependencies

These compile fixtures depend on rustc, the GCC backend under test, and the language/library features imported in the file. They are orchestrated by the lang-test harness rather than by Cargo manifests.

## Integration Points

The file integrates with `tests/lang_tests.rs` compile-mode discovery, which extracts the leading `// Compiler:` block as expected diagnostics and invokes rustc with `-Zcodegen-backend`.

## Risks

The risk is ABI/type lowering assuming the source and destination argument lists are structurally identical after ignoring zero-sized values.

## Test and Build Signals

The signal is successful library compilation without backend assertion failures or miscompiled function pointer calls.
