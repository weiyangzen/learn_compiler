# Research: sources/newlib-cygwin/include/opcode/rx.h

## Purpose
`rx.h` defines the semantic decoder output and API for Renesas RX instructions. It provides a structured representation for libopcodes users, simulators, GDB analyzers, and disassemblers.

## Important APIs/Data Structures
`RX_Size` distinguishes byte, signed/unsigned byte, word, signed/unsigned word, 3-byte, long, and any-size operations. `RX_Operand_Type` models immediate, register, indirect, postincrement, predecrement, condition, flag, and two-register indexed operands. `RX_Opcode_ID` enumerates move, ALU, branch, call/return, string, multiply-accumulate, saturation, floating-point, bit, PSW, interrupt, stop/wait, and condition-set operations.

Condition constants `RXC_*` map names such as `eq/z`, `ne/nz`, carry, signed comparisons, overflow, always, and never to encoded values. `RX_Opcode_Operand` stores operand type, register, addend, and size. `RX_Opcode_Decoded` stores opcode id, instruction length, prefix, syntax string, operation size, three operands, and flag update masks. `rx_decode_opcode` is the exported decoder.

## Control Flow
The decoder receives an initial opcode value, output struct, byte-fetch callback, and callback data. It consumes extension bytes as required, fills operands and syntax, and records status flag effects using `flags_0`, `flags_1`, and `flags_s`.

## Dependencies
The header is self-contained in the inspected subset and relies on the external decoder implementation plus caller-provided byte-fetching.

## Integration Points
It integrates RX disassembly, simulation, GDB semantic analysis, flag tracking, complex addressing, floating-point decoding, and string/multiply-accumulate instruction classification.

## Risks
The syntax string has its own percent-format mini-language, so format consumers must match decoder output exactly. Register numbers encode general registers, control registers, and condition codes in distinct ranges. Flag computation is compact and easy to misapply if consumers ignore the documented formula.

## Test/Build Signals
Signals include RX decoder tests across operand types, syntax-format rendering tests, flag-effect tests, callback short-read tests, and disassembler/simulator round trips for variable-length instructions.
