# Research: sources/rust/tests/codegen-llvm/asm/x86-clobber_abi.rs

## Purpose

`sources/rust/tests/codegen-llvm/asm/x86-clobber_abi.rs` is a LLVM IR codegen compiletest fixture. This fixture exercises inline or global assembly lowering for x86 clobber abi and checks the emitted LLVM IR constraints or assembly integration. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `clobber_sysv64`, `clobber_win64`, `clobber_sysv64_edx`, `clobber_win64_edx`. Imports/includes: `std::arch::asm`. Crate attributes/features: `crate_type = "rlib"`. The file carries 8 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `clobber_sysv64`, `clobber_win64`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `clobber_sysv64`, `clobber_win64`, `clobber_sysv64_edx`, `clobber_win64_edx`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `std::arch::asm`; Rust inline/global assembly support.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `clobber_sysv64`, `clobber_win64`, `clobber_sysv64_edx`, `clobber_win64_edx` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `compile-flags: -Copt-level=3`; `only-x86_64`. The file carries 8 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `clobber_sysv64`, `clobber_win64`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
