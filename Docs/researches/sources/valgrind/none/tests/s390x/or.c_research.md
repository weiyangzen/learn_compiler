# Research: sources/valgrind/none/tests/s390x/or.c

## Purpose
`or.c` tests s390x OR instruction families across register, memory, and immediate forms.

## Important APIs/Data Structures
It defines raw encodings for `oihh`, `oihl`, `oilh`, and `oill`, and uses `or.h` sweep macros for register/register, register/memory, memory/immediate, and extended forms.

## Control Flow
`main` runs immediate instruction sweeps and calls `do_regmem_insns` for many source operand patterns. The helpers invoke macros for `or`, `ogr`, `o`, `oy`, `og`, and immediate memory forms.

## Dependencies
It includes `or.h` and `opcodes.h`, plus standard I/O and s390x inline assembly.

## Integration Points
This is the OR counterpart to the insert/multiply sweep style and provides deterministic output for logical-instruction emulation.

## Risks
Condition-code behavior for OR is part of the printed test path; macro clobbers and fixed registers must preserve that. Manual `.long` immediate encodings are easy to mistype.

## Test/Build Signals
Successful execution prints complete OR result sweeps with stable before/operand/result values.
