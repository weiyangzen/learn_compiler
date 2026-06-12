# Research: sources/rust/tests/codegen-llvm/asm/s390x-clobbers.rs

## Purpose

`sources/rust/tests/codegen-llvm/asm/s390x-clobbers.rs` is a LLVM IR codegen compiletest fixture. This fixture exercises inline or global assembly lowering for s390x clobbers and checks the emitted LLVM IR constraints or assembly integration. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `cc_clobber`, `no_clobber`, `a2_clobber`, `v0_clobber`, `clobber_abi`. Imports/includes: `minicore::*`, `minicore`. Crate attributes/features: `crate_type = "rlib"`, `feature(no_core)`, `no_core`. The file carries 10 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `cc_clobber`, `call`, `no_clobber`, `a2_clobber`, `v0_clobber`, `clobber_abi`, `asm`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `cc_clobber`, `no_clobber`, `a2_clobber`, `v0_clobber`, `clobber_abi`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `minicore::*`, `minicore`; the compiletest-provided `minicore` crate; Rust inline/global assembly support; LLVM target components `systemz`; targets `s390x-unknown-linux-gnu`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `cc_clobber`, `no_clobber`, `a2_clobber`, `v0_clobber`, `clobber_abi` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `add-minicore`; `revisions: s390x`; `[s390x] compile-flags: --target s390x-unknown-linux-gnu -C target-cpu=z10`; `[s390x] needs-llvm-components: systemz`. The file carries 10 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `cc_clobber`, `call`, `no_clobber`, `a2_clobber`, `v0_clobber`, `clobber_abi`, `asm`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
