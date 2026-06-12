# Research: sources/newlib-cygwin/include/opcode/xgate.h

## Purpose
Declares the Freescale XGATE opcode metadata interface for GNU opcodes consumers. It captures condition-code bits, cycle access classes, operand format strings, macro pseudo-instruction formats, and CPU variant masks.

## Important APIs/Data Structures
`struct xgate_opcode` is the central table record with mnemonic, constraints, bit format, encoded opcode mask, size, cycle range, flag masks, and architecture mask. `xgate_opcodes[]` and `xgate_num_opcodes` are extern table exports.

## Control Flow
No functions are implemented here. Assembly and disassembly code iterate `xgate_opcodes`, compare mnemonic/format/architecture fields, then use constraint and format strings to validate operands and encode or decode bits.

## Dependencies
The header is standalone. It expects a separately compiled opcode table definition to provide the extern symbols.

## Integration Points
Used by GAS and libopcodes XGATE target support. `XGATE_OP_*` strings are consumed by operand recognizers, while `XGATE_CYCLE_*` and CCR masks feed disassembly annotations or scheduling/cycle reporting.

## Risks
The table order is explicitly not stable, so consumers must not rely on declaration order. Format strings are compact mini-languages; mismatches between table definitions and parser code cause silent misassembly risk.

## Test/Build Signals
Target build should resolve `xgate_opcodes` and `xgate_num_opcodes`. ISA tests should exercise all operand forms, macro expansions, architecture filtering, and CCR/cycle metadata.
