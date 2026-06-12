# Research: sources/valgrind/none/tests/s390x/mul.c

## Purpose
`mul.c` tests standard s390x multiply instruction families across register, memory, and immediate forms.

## Important APIs/Data Structures
It defines instruction string macros for `mhi`, `mghi`, `m`, `mr`, `mh`, `mlg`, `mlgr`, `ml`, `mlr`, `ms`, `msr`, `msg`, `msgr`, `msgf`, `msgfr`, and `msy`. Shared sweep macros come from `mul.h`.

## Control Flow
`main` runs `for_each_m2(do_regmem_insns)` over representative multiplier values, then calls `do_imm_insns` for signed 16-bit immediate boundary values.

## Dependencies
It includes `mul.h` for execution wrappers and `opcodes.h` for any encoded macro support, plus s390x assembler mnemonics.

## Integration Points
This is the baseline multiply regression file used alongside `mul_GE.c` and `mul-z14.c`.

## Risks
The output combines signed and unsigned interpretations through raw bit patterns. Register-pair instructions rely on even/paired register allocation represented by `unsigned __int128`.

## Test/Build Signals
Successful execution prints deterministic product high/low halves and condition codes for every sweep case.
