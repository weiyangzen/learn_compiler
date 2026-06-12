# Research: sources/rust/tests/codegen-llvm/asm/aarch64-clobbers.rs

## Purpose

`sources/rust/tests/codegen-llvm/asm/aarch64-clobbers.rs` is a LLVM IR codegen compiletest fixture. aarch64-unknown-trusty uses aarch64-unknown-unknown-musl which doesn't reserve x18 by default as llvm_target, and pass +reserve-x18 in target-spec. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `cc_clobber`, `no_clobber`, `clobber_abi`. Imports/includes: `minicore::*`, `minicore`. Crate attributes/features: `crate_type = "rlib"`, `feature(no_core)`, `no_core`. The file carries 5 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `cc_clobber`, `call`, `no_clobber`, `clobber_abi`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `cc_clobber`, `no_clobber`, `clobber_abi`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `minicore::*`, `minicore`; the compiletest-provided `minicore` crate; Rust inline/global assembly support; LLVM target components `aarch64`; targets `aarch64-unknown-linux-gnu`, `aarch64-pc-windows-msvc`, `aarch64-unknown-trusty`, `arm64ec-pc-windows-msvc`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `cc_clobber`, `no_clobber`, `clobber_abi` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `add-minicore`; `revisions: aarch64 aarch64_fixed_x18 aarch64_no_x18 aarch64_reserve_x18 arm64ec`; `[aarch64] compile-flags: --target aarch64-unknown-linux-gnu`; `[aarch64] needs-llvm-components: aarch64`; `[aarch64_fixed_x18] compile-flags: --target aarch64-unknown-linux-gnu -Zfixed-x18`; `[aarch64_fixed_x18] needs-llvm-components: aarch64`; `[aarch64_no_x18] compile-flags: --target aarch64-pc-windows-msvc`; `[aarch64_no_x18] needs-llvm-components: aarch64`; `[aarch64_reserve_x18] compile-flags: --target aarch64-unknown-trusty`; `[aarch64_reserve_x18] needs-llvm-components: aarch64`; `[arm64ec] compile-flags: --target arm64ec-pc-windows-msvc`; `[arm64ec] needs-llvm-components: aarch64`. The file carries 5 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `cc_clobber`, `call`, `no_clobber`, `clobber_abi`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
