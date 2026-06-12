# Research: sources/rust/compiler/rustc_target/src/asm/powerpc.rs

## Purpose
Defines PowerPC and PowerPC64 inline assembly register classes, register aliases, target-specific reservations, special registers, operand type support, emission formatting, and overlap relationships.

## Important APIs/Data Structures
- `PowerPCInlineAsmRegClass`: includes GPR classes, `freg`, `vreg`, `vsreg`, condition register classes, `ctr`, `lr`, `xer`, and `spe_acc`.
- Validation filters: `reserved_r13`, `reserved_r29`, `reserved_v20to31`, and `spe_acc_target_check`.
- `supported_types`: GPR width depends on 32-bit versus 64-bit arch; vector classes are feature-gated on `altivec` and `vsx`; special registers are clobber-only.
- `overlapping_regs`: models `cr` versus `cr0`-`cr7`, FPR/VSX aliases, and VSX/Altivec aliases.

## Control Flow
Macro-generated parsing accepts canonical and numeric aliases. Validation applies target-aware filters for AIX, PowerPC32 LLVM reservations, AIX vector ABI choices, and SPE ABI availability. `emit` strips register prefixes for many register kinds, producing assembler-preferred numeric names. Overlap reporting expands full registers to fields and fields to full aliases.

## Dependencies
Uses `std::fmt`, `FxIndexSet`, `rustc_span::Symbol`, shared asm APIs, and target spec fields `CfgAbi`, `RelocModel`, and `Target`.

## Integration Points
`asm/mod.rs` uses this module for `PowerPC` and `PowerPC64`. `InlineAsmClobberAbi` references many of its registers for regular PowerPC and SPE clobber sets.

## Risks
AIX and SPE conditional behavior is sensitive to target spec configuration. VSX/FPR/Altivec aliasing is complex; missing overlap entries could permit unsound operand combinations. Type support has an explicit FIXME around VSX integer support.

## Test/Build Signals
Build catches macro and enum consistency. Tests should cover AIX vector ABI reservations, SPE-only `spe_acc`, PowerPC32-only `r29` rejection, overlap conflicts, and prefix-stripping emission.
