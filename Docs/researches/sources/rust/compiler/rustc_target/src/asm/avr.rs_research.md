# Research: sources/rust/compiler/rustc_target/src/asm/avr.rs

## Purpose
This file defines AVR inline assembly register classes, register aliases, register-pair formatting, reserved-register errors, and overlap relationships.

## Important APIs/Data Structures
- `def_reg_class!` defines `AvrInlineAsmRegClass` with `reg`, `reg_upper`, `reg_pair`, `reg_iw`, and `reg_ptr`.
- Class methods expose `h`/`l` modifiers for pair-like classes and type support for I8 or I16 operands.
- `def_regs!` defines general registers, upper registers, register pairs, pointer registers `X` and `Z`, and reserved/error names.
- `emit_pairs!` maps pair registers to full, high, or low textual names.
- `AvrInlineAsmReg::emit` and `overlapping_regs` handle output and conflict enumeration.

## Control Flow
Validation uses class/type compatibility and macro-generated register alias tables. Reserved entries reject frame pointer `Y`, stack pointer names, and LLVM-reserved r0/r1 variants. Emission expands pair registers to colon-separated names or high/low component names based on optional modifiers. Overlap reporting emits the selected register and associated pair/component aliases.

## Dependencies
The file depends on the shared inline-asm types `InlineAsmArch`, `InlineAsmType`, and `ModifierInfo`, plus `rustc_span::Symbol` and `fmt::Write`.

## Integration Points
These definitions are consumed by the generic inline-asm parser and validator for AVR targets. The reserved r0/r1 note is tied to clobber ABI soundness because LLVM may use those registers internally.

## Risks
- Register-pair naming must match backend syntax expectations, including `r25:r24` style output.
- Reserved-register errors protect ABI/backend assumptions; relaxing them without clobber updates can be unsound.
- Overlap relationships must stay complete for pair and pointer aliases.

## Test/Build Signals
Signals include AVR inline-asm tests for register classes, `h`/`l` modifiers, pair emission, reserved register errors, and clobber overlap behavior.
