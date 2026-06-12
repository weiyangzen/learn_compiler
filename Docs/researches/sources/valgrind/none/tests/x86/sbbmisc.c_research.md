# Research: sources/valgrind/none/tests/x86/sbbmisc.c

## Purpose

`sbbmisc.c` tests miscellaneous `sbb` and `adc` cases across byte, word, and dword operands. It focuses on carry-flag input by running each instruction once after `clc` and once after `stc`.

## Important APIs/Data Structures

The file includes `tests/asm.h` and `<stdio.h>`, defines global byte/word/dword input and output variables, and declares assembly helpers `sbb_ib_al`, `sbb_iw_ax`, `sbb_il_eax`, `sbb_eb_gb`, `sbb_eb_gb_2`, `adc_eb_gb`, `adc_eb_gb_2`, `adc_ib_al`, `adc_iw_ax`, and `adc_il_eax`.

## Control Flow

Each helper loads a global input into an accumulator or byte register, clears carry, executes one subtract/add-with-carry form, stores the first result, reloads input, sets carry, executes the same instruction, and stores the second result. `main` seeds inputs for ten cases and prints paired results `r1` through `r10`.

## Dependencies

The source depends on `VG_SYM` from `tests/asm.h`, top-level x86 assembly, global symbol addressing, and C `printf`. It uses `%al`, `%ax`, `%eax`, `%cl`, and `%dh`, with `%ecx` saved/restored in helpers that use `%cl`.

## Integration Points

It integrates with Valgrind's arithmetic flag handling and decoder support for immediate, memory, and register forms of `sbb` and `adc`. It is a compact regression for carry-in semantics independent of later flag consumers.

## Risks

Risks include signedness confusion in printed `char` and `short` results, incorrect carry-in application, partial-register handling for high-byte registers like `%dh`, and symbol decoration errors if `VG_SYM` is not used consistently.

## Test/Build Signals

Good signals are successful assembly and ten deterministic result lines. Differences between the clear-carry and set-carry outputs are the key behavioral signal for each instruction form.
