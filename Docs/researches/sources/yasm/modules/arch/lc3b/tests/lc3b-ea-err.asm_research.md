# Research: sources/yasm/modules/arch/lc3b/tests/lc3b-ea-err.asm

## Purpose
Negative LC-3b test for unsupported effective-address syntax.

## Important APIs/Data Structures
Contains `ld r5, [r6+5]`, a register-plus-displacement memory operand.

## Control Flow
The parser/backend should reject this addressing form for LC-3b rather than encoding it as a legal load.

## Dependencies
Depends on LC-3b effective-address parsing, register parsing, and diagnostics.

## Integration Points
Integrates LC-3b architecture syntax restrictions with the test harness expected `.errwarn` file.

## Risks
Risk is accepting x86-like bracketed addressing in the LC-3b backend, which would hide syntax errors.

## Test/Build Signals
Expected signal is assembler failure with the matching LC-3b EA diagnostic.
