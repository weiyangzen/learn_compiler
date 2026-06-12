# Research: sources/rust/tests/codegen-llvm/abi-repr-ext.rs

## Purpose

`sources/rust/tests/codegen-llvm/abi-repr-ext.rs` is a LLVM IR codegen compiletest fixture. See bottom of file for a corresponding C source file that is meant to yield equivalent declarations. To accommodate rust#97800, one might consider writing the below as: `define{{( dso_local)?}} noundef{{( signext)?}} i8 @test()` but based on rust#80556, it seems important to actually check for the presence of the `signext` for those targets where we expect it. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `test`. Types/data structures: `enum Type`. Imports/includes: `minicore::*`, `minicore`. Crate attributes/features: `feature(no_core, lang_items)`, `crate_type = "lib"`, `no_std`, `no_core`. The file carries 2 FileCheck-style expectation lines; prefixes `CHECK`, `CHECK-SAME`; notable checked labels/symbols `define`, `i8`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `test`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `minicore::*`, `minicore`; the compiletest-provided `minicore` crate; LLVM target components `x86`, `aarch64`, `arm`, `riscv`; targets `x86_64-unknown-uefi`, `i686-unknown-linux-musl`, `aarch64-pc-windows-msvc`, `aarch64-unknown-linux-gnu`, `aarch64-apple-darwin`, `armv7r-none-eabi`, `riscv64gc-unknown-none-elf`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `test` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `add-minicore`; `compile-flags: -Copt-level=3`; `revisions:x86_64 i686 aarch64-apple aarch64-windows aarch64-linux arm riscv`; `[x86_64] compile-flags: --target x86_64-unknown-uefi`; `[x86_64] needs-llvm-components: x86`; `[i686] compile-flags: --target i686-unknown-linux-musl`; `[i686] needs-llvm-components: x86`; `[aarch64-windows] compile-flags: --target aarch64-pc-windows-msvc`; `[aarch64-windows] needs-llvm-components: aarch64`; `[aarch64-linux] compile-flags: --target aarch64-unknown-linux-gnu`; `[aarch64-linux] needs-llvm-components: aarch64`; `[aarch64-apple] compile-flags: --target aarch64-apple-darwin`; and 5 more. The file carries 2 FileCheck-style expectation lines; prefixes `CHECK`, `CHECK-SAME`; notable checked labels/symbols `define`, `i8`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
