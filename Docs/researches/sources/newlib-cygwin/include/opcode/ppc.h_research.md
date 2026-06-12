# Research: sources/newlib-cygwin/include/opcode/ppc.h

## Purpose
`ppc.h` is the PowerPC/POWER opcode, operand, macro, CPU-feature, and VLE contract for GDB, GAS, and binutils. It gives consumers the table layouts and feature masks needed to encode, decode, gate, and expand instructions.

## Important APIs/Data Structures
`ppc_cpu_t` is a 64-bit feature mask. `struct powerpc_opcode` stores `name`, `opcode`, `mask`, supported `flags`, `deprecated` flags, and an eight-entry operand index list. Extern opcode tables include `powerpc_opcodes[]` and `vle_opcodes[]` with counts.

Feature masks cover POWER, PowerPC, 601, common/any, 64-bit, Altivec, BookE, embedded cores, SPE/EFS, performance/cache/branch lock APUs, POWER4 through POWER8, VSX, VLE, HTM, and others. `struct powerpc_operand` describes bitmask/shift extraction plus optional insert/extract callbacks and syntax flags. Operand flags cover signedness, fake operands, parentheses, CR/GPR/FPR/vector/VSR registers, branch address styles, optional/next operands, DS/DQ fields, and special embedded operands. `struct powerpc_macro` provides textual macro expansion, and `ppc_parse_cpu` parses CPU option strings.

## Control Flow
Assembly selects an opcode row gated by `flags/deprecated`, inserts operands with either generic bitmask/shift logic or custom callbacks, and expands macro rows via `powerpc_macros`. Disassembly matches `opcode/mask`, extracts operands with generic or callback logic, filters dialects, and formats operands according to flags. VLE helpers choose 16-bit versus 32-bit major opcode handling.

## Dependencies
The header includes `bfd_stdint.h` for `uint64_t` and is guarded by `PPC_H`. Table definitions and callback implementations live elsewhere.

## Integration Points
It integrates PowerPC GAS, disassembly, CPU option parsing, VLE support, macro expansion, dialect gating, and operand validation.

## Risks
Feature masks exceed 32 bits, so all consumers must use `ppc_cpu_t`. Callback operands bypass simple bitmask rules and are correctness-critical. Optional/next operand handling is documented as a hack and can affect rotate instruction formatting. VLE major opcode extraction depends on mask width.

## Test/Build Signals
Signals include PowerPC and VLE target builds, CPU parser tests, dialect-gated opcode tests, macro expansion tests, custom operand callback tests, and disassembly round trips for optional and VLE operands.
