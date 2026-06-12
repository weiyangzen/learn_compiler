# Research: sources/rust/compiler/rustc_codegen_gcc/tests/compile/call-llvm-intrinsics.rs

## Purpose

`call-llvm-intrinsics.rs` is a rustc_codegen_gcc compile-only fixture focused on calling a linked LLVM intrinsic symbol from a crate compiled by the GCC backend. It is intended to prove the GCC backend accepts or rejects a narrow source construct with the same front-end behavior expected by rustc.

## Important APIs/Data Structures

The fixture enables `link_llvm_intrinsics`, declares an extern `llvm.sqrt.f32`, defines a `Drop` type `A`, and calls `sqrt(4.0)` inside `do_call`.

## Control Flow

Compilation creates a cleanup-capable scope containing a call to the linked intrinsic. The comments preserve the upstream intent: call the intrinsic directly rather than trying to treat it as an unwind-capable invoke.

## Dependencies

The file depends on the Rust standard/core surface named in the snippet and on the `lang_tester` harness extracting the leading `// Compiler:` metadata. It has no local module dependencies beyond the declarations in the file.

## Integration Points

The fixture is discovered by the GCC backend compile-test runner under `tests/compile`. Its comments provide expected compiler status or stderr snippets, and the source exercises backend lowering without requiring a runtime execution step.

## Risks

The risky area is backend handling of `#[link_name = "llvm.*"]` symbols. Treating such calls as ordinary GCC calls or lowering cleanup edges incorrectly can cause compile failures or wrong exception/unwind behavior.

## Test/Build Signals

A useful signal is that the file is selected by the compile harness and that the emitted status/stderr matches the header. Regressions usually appear as unexpected successful compilation, missing diagnostics, or backend ICEs while lowering the construct.
