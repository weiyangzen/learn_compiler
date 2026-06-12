# Research: sources/newlib-cygwin/include/opcode/tic80.h

## Purpose

`tic80.h` declares the opcode and operand metadata interface for the TI TMS320C80 target used by GDB, GAS, and binutils. It provides the shared table shapes and symbolic-operand helpers needed to assemble and disassemble TIC80 instructions.

## Important APIs and Data Structures

- `struct tic80_opcode` contains the mnemonic, base opcode bits, disassembler mask, opcode flags, and up to eight operand-table indices terminated by zero.
- `tic80_opcodes[]` and `tic80_num_opcodes` expose the opcode table.
- `struct tic80_operand` describes operand bit width, shift, optional custom insert/extract functions, and syntax/type flags.
- `tic80_operands[]` exposes the operand descriptor table.
- Operand flags include register-pair constraints (`TIC80_OPERAND_EVEN`, `TIC80_OPERAND_ODD`), signedness, numeric/symbolic operands, parenthesized addressing, PC-relative offsets, bitfield formatting, `:m` and `:s` modifiers, floating-point values, base-relative offsets, and special endmask handling.
- High-bit operand class flags identify general registers, floating-point accumulators, control registers, condition codes, and bit numbers.
- `struct predefined_symbol`, `tic80_predefined_symbols[]`, and symbol helper functions map symbolic names to encoded values and back.
- Opcode flags `TIC80_VECTOR` and `TIC80_NO_R0_DEST` annotate vector instructions and r0 destination restrictions.

## Control Flow

Assembly starts by matching a mnemonic in `tic80_opcodes`, then walks the operand code list and uses the corresponding `tic80_operand` entries to validate and insert operand bits. If an operand has a custom `insert` callback, the callback handles nontrivial encoding and can report a warning string. Disassembly applies the opcode mask, then extracts operands through either default bit slicing or custom `extract` callbacks. Symbolic operands pass through the predefined-symbol table for names such as control registers or condition codes.

## Dependencies

This header is self-contained apart from definitions supplied by the implementation files that provide `tic80_opcodes`, `tic80_operands`, and predefined symbols. The comments establish a contract with assembler/disassembler code for default insertion and extraction behavior, including signed two's-complement handling.

## Integration Points

GAS uses the opcode table, operand descriptors, and predefined symbols while parsing assembly. The disassembler uses the sorted opcode table and masks to choose mnemonics, then uses operand flags to print registers, condition codes, bit numbers, branch targets, and memory syntax. GDB can share the same metadata for instruction decoding and display.

## Risks

- The header notes that opcode sorting is expected but not currently true, so disassembler match order can be fragile.
- Operand arrays are fixed at eight entries and are terminated by zero; malformed table rows can overrun intended operand parsing or stop early.
- Several operand flags occupy high bits so they can be ORed with numeric values; code must mask with `TIC80_OPERAND_MASK` before interpreting raw values.
- Default insertion uses `(1 << bits)`, so operand widths near the host `int` width require care in implementations.
- Endmask values `0` and `32` assemble to the same encoding, so round-trip tests cannot recover the original source spelling.

## Test and Build Signals

Build signals include successful compilation of clients that initialize `struct tic80_opcode` and `struct tic80_operand` arrays and no pointer type mismatches for insert/extract callbacks. Behavioral tests should cover register pairs, signed immediates, parenthesized memory operands, PC-relative branches, base-relative operands, `:m`/`:s` modifiers, predefined-symbol lookup, vector instructions, and r0 destination rejection.
