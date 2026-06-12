# Research: sources/rust/tests/codegen-llvm/abi-efiapi.rs

## Purpose

`sources/rust/tests/codegen-llvm/abi-efiapi.rs` is a LLVM IR codegen compiletest fixture. Checks if the correct annotation for the efiapi ABI is passed to llvm. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `has_efiapi`. Imports/includes: `minicore::*`, `minicore`. Crate attributes/features: `crate_type = "lib"`, `feature(no_core, lang_items)`, `no_core`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `has_efiapi`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `minicore::*`, `minicore`; the compiletest-provided `minicore` crate; LLVM target components `x86`, `aarch64`, `arm`, `riscv`; targets `x86_64-unknown-uefi`, `i686-unknown-linux-musl`, `aarch64-unknown-none`, `armv7r-none-eabi`, `riscv64gc-unknown-none-elf`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `has_efiapi` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions.

## Test/Build Signals

Compiletest directives include: `add-minicore`; `revisions:x86_64 i686 aarch64 arm riscv`; `[x86_64] compile-flags: --target x86_64-unknown-uefi`; `[x86_64] needs-llvm-components: x86`; `[i686] compile-flags: --target i686-unknown-linux-musl`; `[i686] needs-llvm-components: x86`; `[aarch64] compile-flags: --target aarch64-unknown-none`; `[aarch64] needs-llvm-components: aarch64`; `[arm] compile-flags: --target armv7r-none-eabi`; `[arm] needs-llvm-components: arm`; `[riscv] compile-flags: --target riscv64gc-unknown-none-elf`; `[riscv] needs-llvm-components: riscv`; and 1 more. There are no direct FileCheck expectations in this source; success is primarily compile/build completion or use by dependent tests. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
