# Research: sources/rust/tests/assembly-llvm/wasm_legacy_eh.rs

## Purpose

`sources/rust/tests/assembly-llvm/wasm_legacy_eh.rs` is a assembly-output compiletest fixture. Verifies that user-supplied `-Cllvm-args` can override an LLVM argument that was set in the target spec. The `wasm32-unknown-unknown` target spec pins `-wasm-use-legacy-eh=false`; this test asserts that passing the opposite value via `-Cllvm-args` switches code generation back to the legacy exception-handling instructions. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `may_panic`, `log_number`, `drop`, `test_cleanup`, `test_rtry`. Types/data structures: `struct LogOnDrop`. Crate attributes/features: `crate_type = "lib"`, `feature(core_intrinsics)`. The file carries 22 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-NOT`, `CHECK`; notable checked labels/symbols `test_cleanup`, `try_table`, `catch_all_ref`, `throw_ref`, `call`, `try`, `catch_all`, `rethrow`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `may_panic`, `log_number`, `drop`, `test_cleanup`, `test_rtry`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a assembly comparison case. The symbols `may_panic`, `log_number`, `drop`, `test_cleanup`, `test_rtry` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: assembly text is sensitive to LLVM instruction selection, register allocation, and target syntax changes; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally; negative checks can miss regressions if nearby positive anchors are renamed or removed.

## Test/Build Signals

Compiletest directives include: `only-wasm32`; `assembly-output: emit-asm`; `compile-flags: -C target-feature=+exception-handling`; `compile-flags: -C panic=unwind`; `compile-flags: -C llvm-args=-wasm-use-legacy-eh=true`. The file carries 22 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-NOT`, `CHECK`; notable checked labels/symbols `test_cleanup`, `try_table`, `catch_all_ref`, `throw_ref`, `call`, `try`, `catch_all`, `rethrow`. Expected signal is successful rustc assembly emission followed by FileCheck matching on target assembly.
