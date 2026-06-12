# Research: sources/valgrind/none/tests/ppc32/opcodes.h

## Purpose

`opcodes.h` provides macros for hand-assembling PPC instructions whose textual assembler forms may be unavailable or inconsistent across assembler versions. In this subset it defines encodings for the server-syntax `dcbt` and `dcbtst` data-cache touch instructions.

## Important APIs and Data Structures

- `X20_ASM_DIRECTIVE` is `.long`, so assembled instructions are emitted as raw 32-bit words.
- `X20_*_OFFSET` constants describe bit positions for the X-form fields in Valgrind's right-to-left ordering.
- `X20_ASM` stringifies and combines opcode, TH, RA, RB, XO, and reserved fields into a `.long` expression.
- `X20` is a convenience wrapper over `X20_ASM`.
- `DCBT_S(RA,RB,TH)` and `DCBTST_S(RA,RB,TH)` encode specific data-cache touch instructions.
- `ASM_DCBT` and `ASM_DCBTST` emit volatile inline assembly for the encoded instruction.

## Control Flow

This header has no runtime control flow. It expands macros at compile time into inline assembly statements or assembler string fragments. Callers choose register numbers and hint fields, and the macros construct the raw instruction word.

## Dependencies

- A C preprocessor and assembler accepting `.long` in inline assembly.
- Power ISA field definitions for X-form instructions.
- Callers must pass register numbers, not register names, as noted in the header.

## Integration Points

`jm-insns.c` includes this header and uses the cache-touch instruction macros for miscellaneous PPC data-cache tests. The header is intentionally local to PPC tests and avoids depending on assembler mnemonic support for these specific instruction forms.

## Risks

- Bit offset mistakes produce valid-looking but wrong raw instructions.
- The macros do not validate field widths; invalid register or TH values can overflow into neighboring fields.
- The comment requires definitions to follow Power ISA order, so future additions should preserve that convention for maintainability.
- Because `.long` bypasses mnemonic parsing, disassembly and diagnostics may be less obvious when debugging.

## Test and Build Signals

There is no standalone executable for this header. Build success of sources using `ASM_DCBT` or `ASM_DCBTST`, especially `jm-insns.c`, is the primary signal. Runtime signal is indirect: the including test should execute the emitted data-cache instruction cases without assembler portability failures.
