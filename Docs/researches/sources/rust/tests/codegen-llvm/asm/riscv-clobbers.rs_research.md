# Research: sources/rust/tests/codegen-llvm/asm/riscv-clobbers.rs

## Purpose

`sources/rust/tests/codegen-llvm/asm/riscv-clobbers.rs` is a LLVM IR codegen compiletest fixture. This fixture exercises inline or global assembly lowering for riscv clobbers and checks the emitted LLVM IR constraints or assembly integration. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `flags_clobber`, `no_clobber`, `clobber_abi`. Imports/includes: `minicore::*`, `minicore`. Crate attributes/features: `crate_type = "rlib"`, `feature(no_core)`, `no_core`. The file carries 5 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `flags_clobber`, `call`, `no_clobber`, `clobber_abi`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `flags_clobber`, `no_clobber`, `clobber_abi`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `minicore::*`, `minicore`; the compiletest-provided `minicore` crate; Rust inline/global assembly support; LLVM target components `riscv`; targets `riscv32i-unknown-none-elf`, `riscv64imac-unknown-none-elf`, `riscv32e-unknown-none-elf`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `flags_clobber`, `no_clobber`, `clobber_abi` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `add-minicore`; `assembly-output: emit-asm`; `revisions: rv32i rv64i rv32e`; `[rv32i] compile-flags: --target riscv32i-unknown-none-elf`; `[rv32i] needs-llvm-components: riscv`; `[rv64i] compile-flags: --target riscv64imac-unknown-none-elf`; `[rv64i] needs-llvm-components: riscv`; `[rv32e] compile-flags: --target riscv32e-unknown-none-elf`; `[rv32e] needs-llvm-components: riscv`. The file carries 5 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `flags_clobber`, `call`, `no_clobber`, `clobber_abi`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
