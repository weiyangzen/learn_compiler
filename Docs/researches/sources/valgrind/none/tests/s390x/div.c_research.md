# Research: sources/valgrind/none/tests/s390x/div.c

## Purpose
`div.c` drives s390x divide-instruction coverage by sweeping register and memory divisor forms over selected edge-case dividends and divisors.

## Important APIs/Data Structures
The local driver is `do_regmem_insns(unsigned long m2)`. It uses `memsweep` and `regsweep` macros from `div.h` to exercise `d`, `dr`, `dl`, `dlr`, `dlg`, `dlgr`, `dsg`, `dsgr`, `dsgf`, and `dsgfr`.

## Control Flow
`main` calls `do_regmem_insns` for several 64-bit values chosen around signed, unsigned, high/low-half, and boundary cases. Each macro invocation prints the quotient and remainder produced by the instruction.

## Dependencies
It includes `div.h`, which contains the inline assembly wrappers and formatted output. It otherwise needs only `stdio.h`.

## Integration Points
This is a standalone Valgrind none-tool regression test. The expected output is compared by the test harness to detect divide emulation or translation regressions.

## Risks
The test uses fixed registers 2 and 3 inside macros and relies on s390x register-pair semantics. Invalid divide inputs could trap, so the selected constants must avoid unintended divide exceptions unless expected by the harness.

## Test/Build Signals
Successful execution prints deterministic division lines for every operand form. Build requires an s390x-capable compiler/assembler and the local macro header.
