# Research: sources/valgrind/none/tests/s390x/mul_GE.c

## Purpose
`mul_GE.c` tests general-instruction-extension multiply forms, including fullword/halfword memory and 32-bit immediate variants.

## Important APIs/Data Structures
It defines encoded instruction macros `MSFI`, `MSGFI`, `mhy`, and `mfy`, then uses `ximmsweep` and `memsweep` from `mul.h`.

## Control Flow
`main` runs `for_each_m2(do_regmem_insns)` for memory forms and `do_imm_insns` for immediate values 0, -1, signed 32-bit min, and max.

## Dependencies
It includes `mul.h` and relies on `.insn rilu`/`.insn rxy` encodings for instructions that may not have portable mnemonics.

## Integration Points
This is the general-instruction-extension companion to baseline `mul.c`.

## Risks
Immediate macro output depends on token forms that are valid both as printed hex and as assembler immediates. Manual encodings must be kept in sync with architecture definitions.

## Test/Build Signals
Successful execution prints products for `MSFI`, `MSGFI`, `mhy`, and `mfy` sweeps.
