# Research: sources/valgrind/none/tests/s390x/sub.c

## Purpose
Generates a broad matrix of s390x signed, unsigned, register, memory, borrow, and long-displacement subtraction instruction tests.

## Important APIs/Data Structures
Defines mnemonic macros for `s`, `sh`, `sg`, `sgf`, `sl`, `slg`, `slgf`, `sr`, `sgr`, `sgfr`, `slr`, `slgr`, `slgfr`, `slb`, `slbg`, `slbr`, and `slbgr`. `do_regmem_insns()` applies `sub.h` sweep macros to each instruction family.

## Control Flow
`main()` calls `for_each_m2(do_regmem_insns)`, causing every right-hand edge value to be tested against every left-hand edge value and instruction form.

## Dependencies
Depends on local `sub.h` and `opcodes.h`. It requires assembler support for the named subtraction mnemonics plus opcode macros `SHY`, `SLY`, and `SY`.

## Integration Points
Primary s390x subtraction regression for Valgrind's instruction decoder and CC/result semantics.

## Risks
The output matrix is large; diagnosis requires matching a printed instruction line to the macro expansion. Duplicate `sgf` macro definition is harmless but a maintenance smell. Expected output changes with any sweep-set edit.

## Test/Build Signals
Passing output is a deterministic set of subtraction result lines with `(cc=N)`. Build failures usually indicate missing opcode macro support or assembler mnemonic support.
