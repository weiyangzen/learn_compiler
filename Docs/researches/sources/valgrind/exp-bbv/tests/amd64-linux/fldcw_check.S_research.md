# Research: sources/valgrind/exp-bbv/tests/amd64-linux/fldcw_check.S

## Purpose
This amd64 assembly test validates exp-bbv's detection and reporting of `fldcw` instructions. It covers similar non-`fldcw` x87 encodings, many addressing forms, and a looped floating-point-to-integer rounding sequence.

## Important APIs/data structures
The file defines `_start` plus labeled sections for similar instructions, stack addressing, 64-bit register addressing, 32-bit address-size encoded forms, 8-bit and 32-bit offsets, the main loop, error output, and exit. Data symbols include `saved_cw`, `cw`, `result`, `three`, and `error`.

## Control flow
The test executes x87 constants that share `0xd9` opcode space but should not count as `fldcw`, then runs `fnstcw`/`fldcw` sequences through stack and register-based addresses. Some 32-bit address forms are hand-encoded with `.byte`. A 1024-iteration loop changes the floating-point control word to round a double value to integer, restores the old control word, checks the integer result, and exits or prints an error.

## Dependencies
It depends on x87 instruction support, amd64 Linux syscalls, and assembler acceptance of the mixed mnemonic and byte-encoded instruction forms. It is freestanding and uses no libc.

## Integration points
This program directly targets `get_inst_type()` and `per_instruction_BBV_fldcw()` in `bbv_main.c`. Expected exp-bbv stderr should report the total `fldcw` instruction count.

## Risks
The manual opcode detector in `bbv_main.c` only checks selected bytes and may not match all address-size prefix cases. Hand-encoded instructions are fragile across assembler/linker modes, and x87 environment behavior can differ on unusual platforms or emulation layers.

## Test/build signals
The program should exit zero and not print `Error! Wrong result!`. Under exp-bbv, the filtered stderr should include the expected `Total fldcw instructions` value.
