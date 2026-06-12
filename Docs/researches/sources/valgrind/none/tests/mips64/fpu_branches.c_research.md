# Research: sources/valgrind/none/tests/mips64/fpu_branches.c

## Purpose
This file tests MIPS64 floating-point condition and branch instructions under Valgrind. It covers `bc1f`, `bc1t`, branch-likely forms `bc1fl` and `bc1tl`, and the legacy floating-point compare predicates such as `c.eq.s`, `c.un.d`, `c.lt.s`, and their ordered/unordered/signaling variants.

## Important APIs/data structures
The file has only `main()`, with all instruction behavior wrapped by macros from `macro_fpu.h`: `TESTINST1s`, `TESTINST1d`, `TESTINST2s`, `TESTINST2d`, `TESTINST_CONDs`, and `TESTINST_CONDd`. Test data comes indirectly from floating-point operand arrays and `MAX_ARR` exposed through the macro header.

## Control flow
The whole body is gated by `defined(__mips_hard_float) && (__mips_isa_rev < 6)`, so the file is inert on soft-float and r6 targets. For each instruction family, `main()` prints a descriptive banner, loops over `MAX_ARR`, and invokes both single- and double-precision macro variants. Branch tests first set a compare condition and then select between adding `fs` or `ft` into the output. Predicate tests execute a compare instruction, branch on false with `bc1f`, and print whether the output remained the original source or incorporated the second operand.

## Dependencies
The file includes `stdio.h` and `macro_fpu.h`. Within this work item, `macro_fpu.h` supplies the operand arrays and all inline assembly used for condition setup, branch labels, branch-delay slots, and formatted output.

## Integration points
The file integrates with the MIPS64 Valgrind test suite as a stdout-based instruction semantics check. It is also an important consumer of the branch and compare macro definitions in `macro_fpu.h`, validating not just arithmetic results but control-flow translation through the JIT.

## Risks
Because this is pre-r6-only, it does not protect r6 compare/branch behavior. Branch labels are synthesized from instruction names and loop indices inside macros; any macro expansion collision or assembler syntax change can break the test. The banners describe expected high-level behavior, but the actual correctness oracle is the printed trace, so changes to float formatting or operand arrays can cause broad expected-output churn.

## Test/build signals
The strongest signal is a successful pre-r6 hard-float build and exact stdout match for every branch and compare section. On r6 or soft-float builds, the expected behavior is effectively no instruction trace beyond returning from `main()`.
