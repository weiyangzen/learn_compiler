# Research: sources/rust/compiler/rustc_target/src/asm/csky.rs

## Purpose
This file defines CSKY inline assembly register classes, aliases, supported operand types, reserved-register errors, and register emission.

## Important APIs/Data Structures
- `def_reg_class!` defines `CSKYInlineAsmRegClass` with `reg` and `freg`.
- `supported_types` allows I8/I16/I32 for general registers and F32 for floating registers.
- `def_regs!` defines general register aliases such as `a0`, `l0`, and `t0`, floating aliases `frN`/`vrN`, and multiple reserved/error aliases.
- `CSKYInlineAsmReg::emit` writes the canonical register name.

## Control Flow
The register-class methods do not provide modifiers or suggestions; validation is driven by class/type support and the macro-generated register table. Reserved aliases reject base pointer, frame pointer, stack pointer, link register, TLS, global pointer, and ABI-reserved registers. Emission is direct and unmodified.

## Dependencies
The file depends on the shared inline-asm abstractions `InlineAsmArch`, `InlineAsmType`, `ModifierInfo`, `Symbol`, and `fmt::Write`.

## Integration Points
These definitions are consumed by Rust's generic inline-asm infrastructure for CSKY targets. Comments tie the reserved-register set to LLVM's CSKY register information.

## Risks
- Some register comments mention feature availability (`e2`, high-register), but this file does not enforce those features.
- Reserved-register spelling includes several aliases; missing an alias could allow invalid operands.
- The TLS error string contains a typo (`reserver`) but is part of user-facing diagnostics.

## Test/Build Signals
Signals include CSKY inline-asm tests for class/type validation, reserved-register diagnostics, alias parsing, and emitted register names.
