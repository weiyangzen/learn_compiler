# Research: sources/rustc_codegen_gcc/tests/compile/call-llvm-intrinsics.rs

## Purpose

This compile fixture ensures calls to LLVM-named intrinsics linked through `link_llvm_intrinsics` are emitted as ordinary calls, not unwinding invokes, even when a local `Drop` value is live.

## Important APIs and Data Structures

Important items are the `A` drop type, `extern "C"` declaration with `#[link_name = "llvm.sqrt.f32"]`, and `do_call` creating `_a` before calling `sqrt`.

## Control Flow

`do_call` constructs a droppable guard, enters unsafe code, and calls the intrinsic declaration with `4.0`. The comments document expected call-style codegen.

## Dependencies

These compile fixtures depend on rustc, the GCC backend under test, and the language/library features imported in the file. They are orchestrated by the lang-test harness rather than by Cargo manifests.

## Integration Points

The file integrates with `tests/lang_tests.rs` compile-mode discovery, which extracts the leading `// Compiler:` block as expected diagnostics and invokes rustc with `-Zcodegen-backend`.

## Risks

The risk is treating intrinsic calls as potentially unwinding or otherwise special in a way that conflicts with GCC backend lowering.

## Test and Build Signals

The signal is successful compilation and inspection-oriented expectations that the intrinsic call is represented as a direct call.
