# Research: sources/rust/tests/ui/asm/cortex-r82.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `cortex-r82.rs`. Its local comment context identifies the scenario as: "Codegen test of mandatory Cortex-R82 extensions".

## Important APIs/Data Structures
Declared items include `mandatory_extensions`, `feat_pmuv3`, `feat_ssbs`, `feat_ssbs2`, `feat_sb`, `feat_specres`, `feat_dgh`, `feat_rdm`, `feat_pan2`, `feat_dpb`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
The fixture defines helper functions (`mandatory_extensions`, `feat_pmuv3`, `feat_ssbs`, `feat_ssbs2`, `feat_sb`, `feat_specres`, `feat_dgh`, `feat_rdm`) that are reached through direct calls, auxiliary-crate use, or compile-time checking.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `compile-flags: --target aarch64v8r-unknown-none -C target-cpu=cortex-r82`
- `needs-llvm-components: aarch64`
- `ignore-backends: gcc`
- `#![deny(dead_code)]`
- `#![feature(no_core)]`
- `#![no_core]`
- `#![crate_type = "rlib"]`
- `extern crate minicore`
- `use minicore::*`
- `asm!`

## Integration Points
It integrates with compiletest through explicit `//@ compile-flags` settings that select compiler modes.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes.

## Test/Build Signals
Compiletest directives: compile-flags: --target aarch64v8r-unknown-none -C target-cpu=cortex-r82; needs-llvm-components: aarch64; build-pass; ignore-backends: gcc. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present. The expected build signal is successful checking/building without unexpected diagnostics.
