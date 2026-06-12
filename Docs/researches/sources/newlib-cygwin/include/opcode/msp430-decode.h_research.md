# Research: sources/newlib-cygwin/include/opcode/msp430-decode.h

## Purpose
`msp430-decode.h` defines the decoded-instruction representation and decoder API for TI MSP430 and MSP430X. It is aimed at GDB analysis and disassembly rather than the older static opcode table alone.

## Important APIs/Data Structures
`MSP430_Opcode_ID` enumerates semantic operations such as double-operand ALU instructions, single-operand operations, jumps, calls, pushes/pops, and extended shifts. `MSP430_Operand_Type` models immediate, register, indirect, and post-increment operands. `MSP430_Register` names PC, SP, SR, CG, and a none sentinel. `MSP430_Size` distinguishes byte, word, and address-sized operations. `MSP430_Condition` matches encoded jump condition values.

`MSP430_Opcode_Operand` contains operand type, addend, primary/secondary registers, bit number, and condition. `MSP430_Opcode_Decoded` contains source line, opcode id, status flag effects, repeat controls, MSP430X offset mode, byte length, syntax string, size, condition, and destination/source operands. `msp430_decode_opcode` is the exported decoder.

## Control Flow
The decoder is called with an initial opcode word, an output struct, a byte-fetch callback, and callback data. It consumes additional bytes as needed, fills semantic fields, records flag side effects, and returns the decoded size/status.

## Dependencies
This header is self-contained in the inspected subset. It depends on a callback contract for fetching subsequent bytes and on consumers treating `op[0]` as destination and `op[1]` as source.

## Integration Points
It integrates libopcodes decoding with GDB analyzers, simulators, and disassemblers that need semantic flag and operand information rather than only textual mnemonics.

## Risks
Bitfields in the decoded structs are ABI-sensitive across compilers if shared as binary data. MSP430X repeat and offset flags change operand interpretation, so callers must initialize and inspect the full decoded struct. The callback must provide enough bytes for extension words.

## Test/Build Signals
Signals include decoder unit tests for each opcode family, MSP430X repeat/extension cases, status flag effect checks, callback short-read handling, and GDB disassembly/analyzer tests.
