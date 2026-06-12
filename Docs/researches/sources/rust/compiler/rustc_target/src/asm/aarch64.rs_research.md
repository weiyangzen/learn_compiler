# Research: sources/rust/compiler/rustc_target/src/asm/aarch64.rs

## Purpose
This file defines AArch64 inline assembly register classes, concrete registers, type support, modifiers, target-specific reservations, and register emission.

## Important APIs/Data Structures
- `def_reg_class!` defines `AArch64InlineAsmRegClass` with `reg`, `vreg`, `vreg_low16`, and `preg`.
- Class methods provide valid modifiers, suggested modifiers, default modifiers, and supported `InlineAsmType` sets.
- `target_reserves_x18`, `reserved_x18`, and `restricted_for_arm64ec` validate target-specific register restrictions.
- `def_regs!` defines integer, vector, predicate, and error-only register names and aliases.
- `AArch64InlineAsmReg::emit`, `reg_index`, and `vreg_index` render register names and recover numeric indices.

## Control Flow
Type validation starts from the selected register class and optional target features such as `neon`. Modifier logic chooses width-specific register names for integer and vector classes. Register parsing/validation uses macro-generated tables and per-register callbacks for x18 reservation and Arm64EC restrictions. Emission maps integer and vector registers to the requested/default prefix plus numeric index, while predicate registers use their canonical names.

## Dependencies
The file depends on `InlineAsmArch`, `InlineAsmType`, `ModifierInfo`, `Target`, `RelocModel`, `Env`, `Os`, target feature `Symbol`s, and `FxIndexSet`.

## Integration Points
The shared inline-asm machinery uses these definitions for `asm!` operand validation, register alias lookup, clobber checking, and final assembly text on AArch64 and Arm64EC targets. The x18 reservation logic mirrors LLVM target behavior and target option conventions.

## Risks
- x18 reservation must track target OS/env and `+reserve-x18` behavior.
- Arm64EC rejects a subset of integer, vector, and predicate registers; future SVE support must preserve those restrictions.
- Missing x19 and x29 mean enum discriminants do not directly match integer register numbers, requiring the explicit `reg_index` mapping.
- Supported vector types depend on target features such as `neon`.

## Test/Build Signals
Signals include inline-asm UI tests for AArch64 register classes/modifiers, target-specific x18 and Arm64EC restriction tests, and codegen tests that inspect emitted register names.
