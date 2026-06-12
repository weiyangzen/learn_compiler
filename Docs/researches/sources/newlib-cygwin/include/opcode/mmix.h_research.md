# Research: sources/newlib-cygwin/include/opcode/mmix.h

## Purpose
`mmix.h` defines the public opcode table interface for Donald Knuth's MMIX architecture. It describes special registers, instruction categories, operand forms, and constants needed to assemble, disassemble, classify, and synthesize MMIX instructions.

## Important APIs/Data Structures
`struct mmix_spec_reg` maps special-register names to register numbers and supports synonyms by using a null-name terminator instead of direct indexing. `enum mmix_insn_type` classifies opcodes as pseudo, normal, branch, conditional branch, memory access by size, block access, or subroutine jump. `enum mmix_operands_type` is the operand grammar and covers register triples, optional Z operands, `JMP`, `PUSHGO`, rounded floating forms, pseudo-directives like `LOC` and `BYTE`, special-register `GET/PUT`, and MMIXAL-compatible forms. `struct mmix_opcode` holds `name`, `match`, `lose`, operand type, and instruction type.

Extern tables are `mmix_opcodes[]` and null-terminated `mmix_spec_regs[]`. Constants such as `PUSHGO_INSN_BYTE`, `GO_INSN_BYTE`, `SETL/INCML/INCMH/INCH`, `SWYM_INSN_BYTE`, `JMP_INSN_BYTE`, and `MAX_GREGS` support padding, address synthesis, and global register allocation limits.

## Control Flow
Disassembly matches opcodes by checking required bits in `match` while excluding bits in `lose`, then formats operands according to `operands` and classifies behavior through `type`. Assembly parses operands using the selected `mmix_operands_type`, then emits bytes using the opcode template and operand-specific field rules.

## Dependencies
The header has no explicit include guard or local includes in the inspected file. It relies on table definitions elsewhere in the opcode library and on consumers agreeing on the enum values and sentinel conventions.

## Integration Points
It integrates MMIX GAS parsing, GDB/binutils disassembly, pseudo-directive handling, special-register lookup, branch classification, memory access classification, and code generation for long address constants.

## Risks
Because operand semantics are encoded as enum values rather than functions, any consumer/table mismatch changes parse behavior. Null-terminated special-register lookup can fail if table definitions omit the terminator. Pseudo-directives share the opcode interface with instructions, so consumers must not assume every table row emits a normal instruction.

## Test/Build Signals
Signals include successful MMIX assembler and disassembler builds, round trips for branch, memory, special-register, and pseudo-directive forms, and tests for synthesized address loads using the instruction byte constants.
