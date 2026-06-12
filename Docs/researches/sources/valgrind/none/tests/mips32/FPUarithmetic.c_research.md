# Research: sources/valgrind/none/tests/mips32/FPUarithmetic.c

## Purpose
This file is a MIPS32 hard-float instruction test for floating-point arithmetic operations. It runs selected single- and double-precision FPU instructions across operand tables and rounding modes, printing the resulting values for comparison.

## Important APIs/data structures
`flt_art_op_t` enumerates operations such as `abs`, `add`, `div`, `mul`, `neg`, `sqrt`, `sub`, `recip`, and `rsqrt` in `.s` and `.d` forms. `round_mode_t` enumerates four rounding modes. Operand arrays `fs_d`, `ft_d`, `fs_f`, and `ft_f` provide 24 test values. Macros `UNOPdd`, `UNOPff`, `BINOPf`, and `BINOPd` wrap inline MIPS assembly.

## Control flow
When `__mips_hard_float` is defined, `main()` prints a banner and iterates operation ids from `ABSS` through `RECIPD`, calling `arithmeticOperations()`. That function loops over rounding modes, sets FCSR bits with `set_rounding_mode()`, then runs the selected inline instruction for each operand index and prints results. If hard float is not enabled, `main()` is a no-op returning 0.

## Dependencies
The substantive test depends on a MIPS hard-float compiler, MIPS inline assembly syntax, FPU control-register instructions `cfc1`/`ctc1`, and ISA revision gates for reciprocal instructions. It includes only standard I/O and stdlib headers.

## Integration points
The file exercises Valgrind's MIPS FPU instruction decoding, execution, FCSR rounding-mode effects, and result formatting across single and double precision. Compile-time guards also integrate with architecture-specific test selection.

## Risks
It is architecture-specific and will not compile as intended on non-MIPS targets except through the fallback branch. Floating-point printed decimals can vary with libprintf formatting and instruction semantics, especially for reciprocal approximation operations.

## Test/build signals
On hard-float MIPS, build success requires assembler support for the listed FPU instructions. Runtime success produces a long deterministic stdout trace grouped by rounding mode and instruction name; on non-hard-float builds the program exits silently.
