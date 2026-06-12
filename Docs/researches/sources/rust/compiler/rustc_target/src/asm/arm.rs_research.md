# Research: sources/rust/compiler/rustc_target/src/asm/arm.rs

## Purpose
This file defines ARM inline assembly register classes, register aliases, target-feature restrictions, vector-register overlap behavior, and emission of modified q-register operands.

## Important APIs/Data Structures
- `def_reg_class!` defines `ArmInlineAsmRegClass` with general, single, double, and quad register classes plus low-register subsets.
- Class methods define q-register modifiers `e`/`f` and supported scalar/vector types gated by `vfp2`, `d32`, and `neon`.
- Restriction helpers include `frame_pointer_is_r7`, `frame_pointer_r11`, `frame_pointer_r7`, `not_thumb1`, and `reserved_r9`.
- `def_regs!` defines r, s, d, and q registers, aliases, and error-only reserved registers.
- `ArmInlineAsmReg::emit` and `overlapping_regs` provide final text output and alias conflict enumeration.

## Control Flow
Validation starts from class/type compatibility, then per-register callbacks reject frame pointers, high registers in Thumb-1 operands, and r9 under RWPI relocation models. Emission prints plain names unless a q-register modifier is present; `e` and `f` map q-register halves to even/odd d-register names. `overlapping_regs` invokes the callback for the selected register and all overlapping q/d/s views.

## Dependencies
The file depends on `InlineAsmArch`, `InlineAsmType`, `ModifierInfo`, `RelocModel`, `Target`, `FxIndexSet<Symbol>`, and target feature symbols such as `thumb_mode` and `thumb2`.

## Integration Points
These definitions feed Rust's ARM `asm!` validation, clobber overlap detection, register-class suggestions, and assembly emission. The frame-pointer and Thumb-1 logic aligns Rust's frontend restrictions with LLVM/backend register allocation assumptions.

## Risks
- Frame-pointer identity differs by Darwin, Windows-like targets, and Thumb mode.
- Thumb-1 high-register handling permits clobbers but rejects operands, so the `is_clobber` flag is semantically important.
- The vector overlap table must stay consistent with ARM's q/d/s register-file views.
- Relocation models `Rwpi` and `RopiRwpi` reserve r9 as static base.

## Test/Build Signals
Useful signals are ARM inline-asm UI tests for register classes, Thumb-1 high-register rejection, frame-pointer errors, r9 RWPI rejection, q-register modifiers, and clobber overlap tests.
