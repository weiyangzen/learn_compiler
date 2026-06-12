# Research: sources/valgrind/none/tests/s390x/rxsbg.c

## Purpose
`rxsbg.c` tests rotate/insert and logical selected-bits instructions over broad immediate-field combinations.

## Important APIs/Data Structures
`DO_RXSBG` executes a supplied macro from `opcodes.h`, captures condition code, and prints the result. Sweep macros `r1sweep`, `r2sweep`, `i3sweep`, `i4sweep`, and `i5sweep` generate operand and immediate combinations.

## Control Flow
`main` applies the full sweep to `RISBG`, `RNSBG`, `ROSBG`, `RXSBG`, and `RISBGN`. Each test starts by setting condition code through `clgr`, executes the bitfield instruction, then prints result and condition code.

## Dependencies
It includes `opcodes.h` for encoded instruction macros and standard I/O. It relies on s390x inline assembly and fixed registers 1 and 2.

## Integration Points
This is a standalone none-tool regression for generalized selected-bits instructions, including condition-code preservation/update behavior.

## Risks
The sweep creates a large output matrix. Immediate values are hexadecimal tokens passed to opcode macros, so formatting errors can change encoded fields.

## Test/Build Signals
Successful execution prints deterministic result lines for all five instruction families.
