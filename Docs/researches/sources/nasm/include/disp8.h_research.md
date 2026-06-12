# Research: sources/nasm/include/disp8.h

## Purpose
`disp8.h` computes EVEX compressed displacement scaling (`disp8*N`) for instructions with tuple types. The disassembler and assembler use this to interpret 8-bit displacements consistently.

## Important APIs/Data Structures
- `get_disp8_shift(const insn *ins)` returns the left-shift applied to an encoded 8-bit displacement.
- It reads `ins->evex_tuple` and EVEX fields `EVEX_B`, `EVEX_W`, and `EVEX_LL`.
- Tuple values include full/half vector, fixed scalar widths, tuple element counts, memory vector fractions, and `DUP`.

## Control Flow
If no tuple is set, the function returns zero. Otherwise it extracts broadcast, W, and vector length fields and switches on tuple type to return the encoding-specific shift. Unknown tuple types fall back to zero.

## Dependencies
It includes `nasm.h` for `insn`, tuple enums, EVEX bitfields, and `getfield()`. It relies on compiler branch hints from common headers.

## Integration Points
`disasm.c` calls `get_disp8_shift()` when decoding ModRM displacements so formatted memory offsets reflect compressed displacement expansion. Assembly effective-address generation should use the same tuple semantics.

## Risks
Tuple formulas are tied to Intel EVEX rules and generated instruction metadata. Missing consideration of rounding/SAE is noted in a comment. Incorrect shifts produce wrong displayed addresses and wrong assembled encodings.

## Test/Build Signals
Tests should include EVEX memory operands across tuple classes, vector lengths, broadcast and non-broadcast forms, and scalar fixed-width forms. Round-trip assemble/disassemble checks are especially useful.
