# Research: sources/rust/tests/assembly-llvm/x86_64-typed-swap.rs

## Purpose

`sources/rust/tests/assembly-llvm/x86_64-typed-swap.rs` is a assembly-output compiletest fixture. Ensure we do better than a long run of byte copies, see <https://github.com/rust-lang/rust/issues/134946> It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `swap_i32`, `swap_pair`, `swap_str`, `swap_simd`, `swap_string`, `swap_44_bytes`. Imports/includes: `std::arch::x86_64::__m128`, `std::mem::swap`. The file carries 39 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`, `CHECK-DAG`, `CHECK-NOT`, `CHECK-COUNT-4`, `CHECK-COUNT-8`; notable checked labels/symbols `swap_i32`, `movl`, `retq`, `swap_pair`, `movq`, `swap_str`, `movups`, `swap_simd`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `swap_i32`, `swap_pair`, `swap_str`, `swap_simd`, `swap_string`, `swap_44_bytes`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `std::arch::x86_64::__m128`, `std::mem::swap`.

## Integration Points

It integrates with the Rust compiletest suite as a assembly comparison case. The symbols `swap_i32`, `swap_pair`, `swap_str`, `swap_simd`, `swap_string`, `swap_44_bytes` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: assembly text is sensitive to LLVM instruction selection, register allocation, and target syntax changes; target-specific assumptions must stay aligned with the declared compiletest revisions; negative checks can miss regressions if nearby positive anchors are renamed or removed.

## Test/Build Signals

Compiletest directives include: `revisions: WIN LIN`; `[WIN] only-windows`; `[LIN] only-linux`; `only-x86_64`; `assembly-output: emit-asm`; `compile-flags: --crate-type=lib -Copt-level=3`. The file carries 39 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`, `CHECK-DAG`, `CHECK-NOT`, `CHECK-COUNT-4`, `CHECK-COUNT-8`; notable checked labels/symbols `swap_i32`, `movl`, `retq`, `swap_pair`, `movq`, `swap_str`, `movups`, `swap_simd`. Expected signal is successful rustc assembly emission followed by FileCheck matching on target assembly.
