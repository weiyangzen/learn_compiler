# Research: sources/rust/tests/ui/asm/aarch64v8r.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `aarch64v8r.rs`. Its local comment context identifies the scenario as: "Codegen test of mandatory Armv8-R AArch64 extensions".

## Important APIs/Data Structures
Declared items include `mandatory_extensions`, `feat_aa64`, `feat_crc32`, `feat_lse`, `feat_pan`, `feat_asmv8p2`, `feat_dpb`, `feat_ras`, `feat_uao`, `feat_lrcpc`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
The fixture defines helper functions (`mandatory_extensions`, `feat_aa64`, `feat_crc32`, `feat_lse`, `feat_pan`, `feat_asmv8p2`, `feat_dpb`, `feat_ras`) that are reached through direct calls, auxiliary-crate use, or compile-time checking.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `revisions: hf sf r82`
- `[hf] compile-flags: --target aarch64v8r-unknown-none`
- `[hf] needs-llvm-components: aarch64`
- `[sf] compile-flags: --target aarch64v8r-unknown-none-softfloat`
- `[sf] needs-llvm-components: aarch64`
- `[r82] compile-flags: --target aarch64v8r-unknown-none -C target-cpu=cortex-r82`
- `[r82] needs-llvm-components: aarch64`
- `ignore-backends: gcc`
- `#![feature(no_core)]`
- `#![no_core]`
- `#![crate_type = "rlib"]`
- `#![deny(dead_code)] // ensures we call all private functions from the public one`
- `extern crate minicore`
- `use minicore::*`
- `asm!`

## Integration Points
It integrates with compiletest through explicit `//@ compile-flags` settings that select compiler modes. Revision directives make one source participate in multiple expected-output scenarios.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes.

## Test/Build Signals
Compiletest directives: revisions: hf sf r82; [hf] compile-flags: --target aarch64v8r-unknown-none; [hf] needs-llvm-components: aarch64; [sf] compile-flags: --target aarch64v8r-unknown-none-softfloat; [sf] needs-llvm-components: aarch64; [r82] compile-flags: --target aarch64v8r-unknown-none -C target-cpu=cortex-r82; [r82] needs-llvm-components: aarch64; build-pass; ignore-backends: gcc. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present. The expected build signal is successful checking/building without unexpected diagnostics.
