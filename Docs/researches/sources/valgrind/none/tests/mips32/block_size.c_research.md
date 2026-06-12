# Research: sources/valgrind/none/tests/mips32/block_size.c

## Purpose
This file tests Valgrind translation across large MIPS basic blocks and branch boundaries. It embeds repeated zero words between labels to stress block sizing and control-flow discovery.

## Important APIs/Data Structures
- `test_block_size1` and `test_block_size2` are `noinline` functions with hand-written MIPS assembly.
- The assembly uses `.set noreorder`, `.set nomacro`, `.rept`, `.word 0`, `b`, `j`, `nop`, and register `$4`.
- `main` converts each function's integer result into a `PASS` or `FAIL` line.

## Control Flow
Each helper branches over a region of repeated zero words, performs a small register update, jumps to an end label, and returns the observed `$4` value. `main` expects both helpers to return zero and prints independent results.

## Dependencies
The file depends on `<stdio.h>`, GCC inline assembly, MIPS assembler directives, and predictable branch-delay behavior under `.set noreorder`.

## Integration Points
`Makefile.am` builds `block_size` and distributes `block_size.vgtest` plus `block_size.stdout.exp`. The test is focused on the Valgrind front end's ability to decode and bound translated MIPS blocks.

## Risks
The repeated `.word 0` data inside executable assembly can be misread as instructions if control-flow boundaries are wrong. Any assembler relaxation, macro expansion, or reordering would undermine the test, hence the explicit `.set` directives. The exact repeat counts are part of the stress case.

## Test/Build Signals
Expected stdout is `test1 - PASS` and `test2 - PASS`. A failure suggests incorrect branch target handling, delay-slot modeling, or translation block sizing around embedded zero words.
