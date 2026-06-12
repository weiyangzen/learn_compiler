# Research: sources/valgrind/VEX/priv/objdump/dis-asm.h

## Purpose
`objdump/dis-asm.h` is a reduced copy of the GNU opcode library disassembler interface. In this VEX subset it provides just enough `disassemble_info`, style enums, callback typedefs, and instruction classification definitions for the embedded S390 disassembler to compile without pulling in full binutils/BFD headers.

## Important APIs/Data Structures
- `enum dis_insn_type` classifies decoded instructions as non-instruction, branch, conditional branch, jump-to-subroutine, and data reference variants.
- `enum disassembler_style` identifies styled output spans such as mnemonic, register, immediate, address, symbol, and comment start.
- `fprintf_ftype` and `fprintf_styled_ftype` describe plain/styled output callbacks.
- `struct disassemble_info` carries output callbacks, stream pointer, address-print callback, decoded-instruction result fields, disassembler options, range limits, and styled-output state.
- Large portions of the upstream interface are disabled with `#if 0`.

## Control Flow
There is no executable control flow in this header. Consumers initialize a `disassemble_info`, pass it to target disassembler code, and read back fields such as `insn_type`, `target`, and `insn_info_valid`.

## Dependencies
The header includes `stubs.h` for BFD-like scalar types, `bool`, and printf-format attributes. It is wrapped for C++ linkage compatibility.

## Integration Points
`dis-init.c` initializes the reduced `disassemble_info`. `s390-dis.c` writes styled text through `fprintf_styled_func`, calls `print_address_func` for PC-relative operands, and updates branch metadata fields. The interface isolates the objdump-derived S390 code from the rest of VEX while still using VEX's formatting callbacks.

## Risks
This is not the full upstream binutils interface. Re-importing newer disassembler code may expect fields hidden by `#if 0`, helper types, memory callbacks, or BFD enums that are absent here. The reduced struct layout must match the fields actually used by `s390-dis.c`; adding a target may require expanding the stub. Style callbacks are trusted to be non-null where used.

## Test/Build Signals
Build failures after an upstream sync usually identify missing `disassemble_info` fields or BFD types. Runtime signals include S390 disassembly producing styled output without touching disabled memory/symbol callbacks and branch metadata being set for branch opcodes.
