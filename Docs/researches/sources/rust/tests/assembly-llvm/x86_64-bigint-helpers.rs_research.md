# Research: sources/rust/tests/assembly-llvm/x86_64-bigint-helpers.rs

## Purpose

`sources/rust/tests/assembly-llvm/x86_64-bigint-helpers.rs` is a assembly-output compiletest fixture. This checks that the `carrying_add` and `borrowing_sub` implementation successfully chain, to catch issues like <https://github.com/rust-lang/rust/issues/85532#issuecomment-2495119815> This forces the ABI to avoid the windows-vs-linux ABI differences. Even if we emit A+B, LLVM will sometimes reorder that to B+A, so this test doesn't actually check which register is mov vs which is adc. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `bigint_chain_carrying_add`, `bigint_chain_borrowing_sub`. Constants/statics: `u64`. Crate attributes/features: `no_std`. The file carries 14 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `bigint_chain_carrying_add`, `mov`, `adc`, `bigint_chain_borrowing_sub`, `sbb`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `bigint_chain_carrying_add`, `bigint_chain_borrowing_sub`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a assembly comparison case. The symbols `bigint_chain_carrying_add`, `bigint_chain_borrowing_sub` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: assembly text is sensitive to LLVM instruction selection, register allocation, and target syntax changes; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `only-x86_64`; `assembly-output: emit-asm`; `compile-flags: --crate-type=lib -Copt-level=3 -C target-cpu=x86-64-v4`; `compile-flags: -C llvm-args=-x86-asm-syntax=intel`. The file carries 14 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `bigint_chain_carrying_add`, `mov`, `adc`, `bigint_chain_borrowing_sub`, `sbb`. Expected signal is successful rustc assembly emission followed by FileCheck matching on target assembly.
