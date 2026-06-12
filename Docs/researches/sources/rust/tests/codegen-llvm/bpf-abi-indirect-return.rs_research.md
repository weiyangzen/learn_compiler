# Research: sources/rust/tests/codegen-llvm/bpf-abi-indirect-return.rs

## Purpose

`sources/rust/tests/codegen-llvm/bpf-abi-indirect-return.rs` is a LLVM IR codegen compiletest fixture. Checks that results larger than one register are returned indirectly It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `outer`, `inner_res`, `inner_big`, `panic`. Types/data structures: `struct Big`. Crate attributes/features: `no_std`. The file carries 6 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-SAME`; notable checked labels/symbols `_ZN`, `ptr`, `i64`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `outer`, `inner_res`, `inner_big`, `panic`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are LLVM target components `bpf`; targets `bpfel-unknown-none`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `outer`, `inner_res`, `inner_big`, `panic` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions.

## Test/Build Signals

Compiletest directives include: `only-bpf`; `needs-llvm-components: bpf`; `compile-flags: --target bpfel-unknown-none`. The file carries 6 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-SAME`; notable checked labels/symbols `_ZN`, `ptr`, `i64`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
