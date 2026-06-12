# Research: sources/valgrind/none/tests/s390x/mul-z14.c

## Purpose
`mul-z14.c` tests z14-era multiply and multiply single/carry variants using encoded instructions not necessarily available as assembler mnemonics.

## Important APIs/Data Structures
It defines instruction string macros for `mg`, `mgh`, `mgrk`, `msc`, `msrkc`, `msgc`, and `msgrkc`, then uses `memsweep` and `regregsweep` from `mul.h`.

## Control Flow
`main` invokes `for_each_m2(do_regmem_insns)`. For each operand value, `do_regmem_insns` sweeps memory and register-register forms and prints 128-bit result halves and condition code.

## Dependencies
It depends entirely on `mul.h` for sweep mechanics and on s390x `.insn` encodings.

## Integration Points
This file extends the shared multiply test framework to z14-specific instruction coverage.

## Risks
Manual opcode encodings are the primary risk. The `mul.h` union/register-pair assumptions must match the instruction form being tested.

## Test/Build Signals
Successful runs print multiply result lines for every z14 instruction and operand. Build requires compiler support for `unsigned __int128`.
