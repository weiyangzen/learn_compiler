# Research: sources/valgrind/none/tests/s390x/disasm-test/generate.c

## Purpose
This file generates temporary C test programs containing inline assembly for selected s390x opcodes. It creates either valid operand combinations or deliberate specification-exception combinations, compiles them, and runs objdump to produce disassembly input for verification.

## Important APIs/Data Structures
Register formatting helpers map numeric registers to `%r`, `%a`, `%f`, and `%v` operands. `field` describes one assignable operand field, including displacement/length/vector subfields for memory operands. `generate_tests(const opcode *, int)` is the exported entry point. Internal functions `iterate()`, `generate()`, `choose_reg_and_iterate()`, and `choose_int_and_iterate()` recursively assign interesting values.

## Control Flow
`generate_tests()` seeds `rand()`, opens `<opcode>-se.c` or `<opcode>-no-se.c`, writes a `main()` containing start/end marker instructions, recursively emits inline assembly statements, compiles the file with configured GCC flags, and disassembles the object with configured objdump. `iterate()` walks each field and either enumerates interesting values, allowed values, or disallowed values depending on operand constraints and test mode.

## Dependencies
It depends on `main.h` for opcode and operand definitions, global tool paths, `fatal()`, `error()`, and `asm_detects_spec_exc()`. It depends on `objdump.h` for `MARK`. Runtime dependencies are GCC, objdump, the shell via `system()`, and s390x assembler support.

## Integration Points
Generated `.c`, `.o`, and `.dump` files feed `verify_spec_exceptions()` through the main driver. The marker instruction bounds the region that `objdump.c` later parses.

## Risks
The generator uses random registers for unconstrained operands but seeds with `42` for reproducibility. It notes a FIXME that repeated register operands may not always get distinct registers, which can hide operand-order mixups. `system()` command construction assumes paths/flags do not require complex shell escaping.

## Test/Build Signals
`generate_tests()` returns the number of emitted asm statements. Debug mode prints compile/disassemble commands; errors are reported if GCC or objdump commands fail.
