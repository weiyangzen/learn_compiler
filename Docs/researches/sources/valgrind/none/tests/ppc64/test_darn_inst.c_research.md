# Research: sources/valgrind/none/tests/ppc64/test_darn_inst.c

## Purpose
`test_darn_inst.c` is a small ISA 3.0 regression test for the PowerPC `darn` random-number instruction. It verifies that the three immediate variants accepted by the instruction return a value other than the architected all-ones error sentinel.

## Important APIs/data structures
The source defines `TRUE`, `FALSE`, and `ERROR`, where `ERROR` is `0xffffffffffffffffULL`. The only runtime variable of interest is `unsigned long long rand`. Three inline assembly blocks execute `darn %0,0`, `darn %0,1`, and `darn %0,2` under `.machine power9`.

## Control flow
When `HAS_ISA_3_00` is defined, `main` initializes `success` to true, executes each `darn` variant, and marks failure if any result equals `ERROR`. It prints a diagnostic for each failed variant and finally emits `Success.` or `Failure.`. Without ISA 3.0 support, it prints `HAS_ISA_3_00 not detected.`.

## Dependencies
The test depends on ppc64 assembler support for Power9 `darn`, GNU inline assembly, and the compile-time `HAS_ISA_3_00` guard. `<altivec.h>` is included under the ISA guard, though the test itself only uses general-purpose registers.

## Integration points
This file fits into Valgrind's ppc64 none tests as decode/runtime coverage for the random-number instruction. The test cannot compare deterministic random values, so it checks the architectural failure code instead.

## Risks
The test is probabilistic only in the sense that random content is not asserted; it assumes the instruction should not return the all-ones error value in the test environment. Hardware or virtualization environments without a working random source may legitimately fail. Removing the feature guard would make the binary unsafe on pre-ISA-3.0 machines.

## Test/build signals
Expected supported output is `Success.`. Failure diagnostics name the failing immediate form. Unsupported builds should emit the ISA skip message. Build failures point to assembler or target-feature mismatch rather than C logic.
