# Research: sources/valgrind/none/tests/amd64/sbbmisc.c

## Purpose
This amd64 test validates miscellaneous `sbb` and `adc` operand forms, especially accumulator-immediate and byte register/memory combinations with carry clear and carry set.

## Important APIs/Data Structures
Global inputs and outputs (`in_b`, `out_b1`, `out_b2`, `in_w`, `out_w*`, `in_l`, `out_l*`, `in_b2`) are shared with assembly helper functions. Helpers include `sbb_ib_al`, `sbb_iw_ax`, `sbb_il_eax`, `sbb_eb_gb`, `sbb_eb_gb_2`, and matching `adc_*` variants. `VG_SYM()` from `tests/asm.h` abstracts symbol naming, with Darwin-specific RIP-relative addressing.

## Control Flow
Each assembly helper loads an input, clears carry, performs the arithmetic instruction, stores the first result, reloads the input, sets carry, performs the same instruction, and stores the second result. `main()` assigns representative inputs, calls each helper, and prints `r1` through `r10`.

## Dependencies
The file depends on `tests/asm.h`, `<stdio.h>`, GCC top-level `asm`, amd64 instruction syntax, and non-PIE-friendly symbol access for non-Darwin platforms.

## Integration Points
The amd64 makefile distributes `sbbmisc.stderr.exp`, `sbbmisc.stdout.exp`, and `sbbmisc.vgtest`, builds `sbbmisc`, and sets `sbbmisc_LDFLAGS = @LDFLAG_NO_PIE@`.

## Risks
Incorrect PIE/link flags can break absolute symbol references. Byte-register combinations using `%dh` and `%cl` are sensitive to register encoding rules. The test records arithmetic results, not full flags.

## Test/Build Signals
Stable stdout lines `r1` through `r10` are the test oracle. Build failures often indicate symbol decoration, addressing-mode, or PIE configuration problems.
