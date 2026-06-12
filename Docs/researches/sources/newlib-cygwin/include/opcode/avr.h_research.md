# Research: sources/newlib-cygwin/include/opcode/avr.h

## Purpose

`avr.h` is a table-definition header for Atmel AVR opcodes. It defines ISA feature masks, operand constraint letters, instruction classification helpers, and a long sequence of `AVR_INSN(...)` entries that are expanded by the includer to generate assembler/disassembler tables.

## Important APIs and Data Structures

- ISA feature bits include `AVR_ISA_1200`, `AVR_ISA_LPM`, `AVR_ISA_LPMX`, `AVR_ISA_SRAM`, `AVR_ISA_MEGA`, `AVR_ISA_MUL`, `AVR_ISA_ELPM`, `AVR_ISA_ELPMX`, `AVR_ISA_SPM`, `AVR_ISA_BRK`, `AVR_ISA_EIND`, `AVR_ISA_MOVW`, `AVR_ISA_SPMX`, `AVR_ISA_DES`, and `AVR_ISA_RMW`.
- ISA aggregate macros define device and architecture families such as `AVR_ISA_TINY1`, `AVR_ISA_2xxx`, `AVR_ISA_M128`, `AVR_ISA_XMEGA`, `AVR_ISA_AVR1`, `AVR_ISA_AVR5`, and `AVR_ISA_AVR6`.
- `REGISTER_P(x)` classifies register operand constraint letters.
- `AVR_UNDEF_P(x)` recognizes undefined operand combinations, `AVR_SKIP_P(x)` identifies skip instructions, and `AVR_DISP0_P(x)` detects zero-displacement load/store forms that should disassemble as simpler names.
- Each `AVR_INSN` entry supplies mnemonic, operand constraint string, bit-pattern string, instruction word count, ISA mask, and base opcode value.
- Constraint letters document register classes, pointer forms, immediate ranges, ports, relative offsets, absolute code addresses, shifted immediates, DES immediates, and optional no-argument forms.

## Control Flow

The includer defines `AVR_INSN` before including this header. The preprocessor then expands every instruction row into the desired representation, such as an opcode table, enum, or decoder data. Assembly uses the mnemonic, constraint string, ISA mask, and bit-pattern fields to validate operands and encode instruction words. Disassembly scans entries in order, making use of aliases and special-case ordering for ambiguous encodings such as zero-displacement `ldd/std` versus `ld/st`.

## Dependencies

The file depends on the includer to define `AVR_INSN`; it intentionally does not define a standalone C struct or table in this header. It is otherwise self-contained and exposes feature constants and classification macros to AVR assembler/disassembler code.

## Integration Points

This is a central data source for AVR GAS and libopcodes users. CPU selection maps devices to `AVR_ISA_*` masks, assembler parsing maps constraint letters to operand classes and relocations, and disassembly relies on entry order for aliases and undefined opcode handling.

## Risks

Because the file is macro-expanded, a missing or incompatible `AVR_INSN` definition breaks inclusion. Entry order matters for disassembly and aliases. Constraint strings encode semantics compactly, so changes require matching parser/encoder support. ISA masks must stay aligned with device families or valid instructions may be accepted for the wrong microcontroller.

## Test and Build Signals

Signals include successful expansion under all intended `AVR_INSN` definitions, correct assembly for every constraint class, correct rejection of undefined register/pointer overlap patterns, expected skip-instruction sizing behavior, correct disassembly of aliases and zero-displacement forms, and feature-gated tests across AVR1/AVR2/AVR5/AVR6/XMEGA-style masks.
