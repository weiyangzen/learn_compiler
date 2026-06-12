# Research: sources/rust/tests/codegen-llvm/asm/powerpc-clobbers.rs

## Purpose

`sources/rust/tests/codegen-llvm/asm/powerpc-clobbers.rs` is a LLVM IR codegen compiletest fixture. Output format depends on the availability of altivec. Output format depends on the availability of vsx. This register is only available on SPE targets. Output format depends on the availability of altivec and vsx Use a nop to prevent aliasing of identical functions here. Use nop; nop to prevent aliasing of identical functions here. Output format depends on the availability of altivec and vsx Use a nop to prevent aliasing of identical functions here. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `cr_clobber`, `cr0_clobber`, `cr5_clobber`, `xer_clobber`, `v0_clobber`, `vs32_clobber`, `spe_acc_clobber`, `clobber_abi`, `clobber_no_preserves_flags`, `cr0_clobber_no_preserves_flags`, `clobber_preservesflags`, `clobber_abi_no_preserves_flags`. Imports/includes: `minicore::*`, `minicore`. Crate attributes/features: `crate_type = "rlib"`, `feature(no_core, asm_experimental_arch)`, `no_core`. The file carries 19 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `cr_clobber`, `call`, `cr0_clobber`, `cr5_clobber`, `xer_clobber`, `v0_clobber`, `vs32_clobber`, `spe_acc_clobber`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `cr_clobber`, `cr0_clobber`, `cr5_clobber`, `xer_clobber`, `v0_clobber`, `vs32_clobber`, `spe_acc_clobber`, `clobber_abi`, `clobber_no_preserves_flags`, `cr0_clobber_no_preserves_flags`, `clobber_preservesflags`, `clobber_abi_no_preserves_flags`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `minicore::*`, `minicore`; the compiletest-provided `minicore` crate; Rust inline/global assembly support; LLVM target components `powerpc`; targets `powerpc-unknown-linux-gnu`, `powerpc64-unknown-linux-gnu`, `powerpc64le-unknown-linux-gnu`, `powerpc-unknown-linux-gnuspe`, `powerpc64-ibm-aix`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `cr_clobber`, `cr0_clobber`, `cr5_clobber`, `xer_clobber`, `v0_clobber`, `vs32_clobber` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `add-minicore`; `revisions: powerpc powerpc64 powerpc64le aix64 powerpcspe`; `[powerpc] compile-flags: --target powerpc-unknown-linux-gnu`; `[powerpc] needs-llvm-components: powerpc`; `[powerpc64] compile-flags: --target powerpc64-unknown-linux-gnu`; `[powerpc64] needs-llvm-components: powerpc`; `[powerpc64le] compile-flags: --target powerpc64le-unknown-linux-gnu`; `[powerpc64le] needs-llvm-components: powerpc`; `[powerpcspe] compile-flags: --target powerpc-unknown-linux-gnuspe`; `[powerpcspe] needs-llvm-components: powerpc`; `[aix64] compile-flags: --target powerpc64-ibm-aix`; `[aix64] needs-llvm-components: powerpc`. The file carries 19 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `cr_clobber`, `call`, `cr0_clobber`, `cr5_clobber`, `xer_clobber`, `v0_clobber`, `vs32_clobber`, `spe_acc_clobber`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
