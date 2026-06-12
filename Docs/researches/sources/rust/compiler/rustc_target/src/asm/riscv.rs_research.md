# Research: sources/rust/compiler/rustc_target/src/asm/riscv.rs

## Purpose
Defines RISC-V inline assembly register classes, register aliases, E-profile restrictions, and supported operand types.

## Important APIs/Data Structures
- `RiscVInlineAsmRegClass`: `reg`, `freg`, and `vreg`.
- `is_e`: detects the `e` target feature, reused by clobber ABI parsing in `asm/mod.rs`.
- `not_e`: validation filter that rejects registers unavailable in RISC-V E.
- `RiscVInlineAsmReg`: GPR, FPR, and vector register enum with ABI aliases.

## Control Flow
Macro-generated parsing accepts `xN` and ABI aliases such as `ra`, `t0`, `a0`, and `fs0`. Validation rejects unavailable E-profile GPRs through `not_e`, plus fixed special registers (`zero`, `sp`, `gp`, `tp`, `fp`) and LLVM-internal `s1`. `emit` writes the canonical register name.

## Dependencies
Uses `std::fmt`, `FxIndexSet`, `rustc_span::{Symbol, sym}`, shared asm APIs, and target spec `RelocModel`/`Target`.

## Integration Points
`asm/mod.rs` maps `RiscV32` and `RiscV64` here. `is_e` also selects the `RiscVE` clobber ABI variant. The register enum contributes GPR/FPR/vector clobber lists.

## Risks
Vector registers are defined but `vreg` has no supported operand types, making them clobber-only. E-profile availability must match psABI/backend behavior. Floating types in GPRs and `freg` feature gates must match target features.

## Test/Build Signals
Tests should check E-profile rejections, reserved-register diagnostics, `RiscV32` versus `RiscV64` scalar widths, feature-gated `freg` types, and clobber ABI selection.
