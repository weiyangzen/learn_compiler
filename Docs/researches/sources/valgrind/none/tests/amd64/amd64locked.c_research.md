# Research: sources/valgrind/none/tests/amd64/amd64locked.c

## Purpose
Stress-tests Valgrind's amd64 translation of lock-prefixed arithmetic, logical, unary, and bit-test memory instructions. It compares a large deterministic output stream through a CRC rather than printing every operation by default.

## Important APIs/Data Structures
Core typedefs define integer widths used by assembly tests. `myrandom` is a deterministic multiply-with-carry generator. CRC support consists of `crc32Table`, `UPDATE_CRC`, `crcBytes`, `crcFinalise`, global `theCRC`, `outBuf`, and `send`. Macro families `GEN_do_locked_G_E`, `GEN_do_locked_imm_E`, and `GEN_do_locked_unary_E` generate many functions for locked operations over a curated `val[]` set. Bit-test helpers include `btsq_mem`, `btsl_mem`, `btsw_mem`, `btr*`, `btc*`, `bt*`, `mash_mem_Q`, `mash_mem_L`, and `mash_mem_W`.

## Control Flow
`main` calls generated locked register/memory tests for add, or, adc, sbb, and, sub, xor across byte/word/long/quad sizes; then immediate-memory variants; then unary dec/inc/neg/not variants. It runs randomized memory bit-test sequences for q/l/w widths, fixed immediate bit-test mashing, finalizes the CRC, and prints PASS or FAIL against expected CRC `0xDF0656F1`.

## Dependencies
Depends on amd64 inline assembly, `lock` instruction semantics, flags manipulation through `pushfq`/`popfq`, C library allocation, and deterministic compiler behavior with `-O` from the makefile.

## Integration Points
Built by `amd64/Makefile.am` with `amd64locked_CFLAGS = $(AM_CFLAGS) -O`. It is paired with `amd64locked.vgtest`, expected stdout, and expected stderr, and validates VEX/Valgrind instruction semantics.

## Risks
The generated test space is dense and assembly-heavy. Compiler constraints are fragile; one helper (`btcw_mem`) visibly repeats output constraints, which is unusual and worth preserving carefully if edited. The expected CRC couples all output formatting, input values, instruction semantics, and iteration counts.

## Test/Build Signals
Passing signal is `amd64locked: PASS: CRCs actual 0xDF0656F1 expected 0xDF0656F1`. A mismatch prints FAIL and suggests setting `VERBOSE` to 1 for diagnosis.
