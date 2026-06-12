# Research: sources/valgrind/none/tests/s390x/comp-1.c

## Purpose
This file is an s390x executable regression test for signed integer comparison instructions. It exercises register-register, register-memory, and register-immediate forms for `cr`, `cgr`, `cgfr`, `c`, `cg`, `cgf`, `cfi`, and `cgfi`, then prints the resulting condition code for a matrix of signed edge values.

## Important APIs/Data Structures
The main APIs are macro test generators: `SCOMP_REG_REG`, `SCOMP_REG_MEM`, and `SCOMP_REG_IMM` execute one instruction and print operands plus `cc`. `run_scomp_reg_reg`, `run_scomp_reg_mem`, and `run_scomp_reg_imm` expand common signed test vectors. The file also locally redefines `RIL_RI` so immediate forms from `opcodes.h` can be emitted as raw `.short` plus `.long` instruction bytes.

## Control Flow
`main()` calls three grouped drivers. Each driver expands the relevant instruction macro across zero, positive, negative, and integer boundary cases. The assembly sequence executes the compare, uses `ipm` and `srl` to isolate the condition code, and reports it through `printf`.

## Dependencies
It depends on standard integer and formatting headers plus `opcodes.h` for encoded immediate instruction macros such as `CFI` and `CGFI`. It requires an s390x-capable compiler/assembler and runtime.

## Integration Points
The test integrates with Valgrind's `none/tests/s390x` suite through deterministic stdout expectations for instruction condition-code behavior under native and translated execution.

## Risks
Inline assembly fixes some operands to registers and relies on GCC s390x constraints (`d`, `Q`). Incorrect host ABI, non-s390x builds, or assembler syntax changes will break the test. Immediate macros only cover 32-bit immediate encodings, so missing listed variants remain untested.

## Test/Build Signals
Successful build requires `opcodes.h` and s390x inline assembly support. Runtime signal is stable printed `cc` values for all cases, especially `INT32` and `INT64` boundary comparisons.
