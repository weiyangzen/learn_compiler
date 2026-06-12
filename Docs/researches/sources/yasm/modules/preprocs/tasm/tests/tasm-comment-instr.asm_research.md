# Research: sources/yasm/modules/preprocs/tasm/tests/tasm-comment-instr.asm

## Purpose
Tests that TASM preprocessing does not misinterpret semicolon-like data inside an instruction's character literal sequence.

## Important APIs/Data Structures
Contains `ansi_normal db 0x27,'[0;40;37m$'`, a data declaration with a semicolon inside a quoted string.

## Control Flow
The preprocessor should pass the string literal intact so the assembler emits the ANSI sequence data.

## Dependencies
Depends on TASM comment recognition respecting quoted strings and raw instruction text.

## Integration Points
Run by `tasmpp_test.sh` and compared with a `.hex` expected output.

## Risks
Naive semicolon stripping would truncate the string at `[0`, changing output. This is a focused guard for quote-aware comment handling.

## Test/Build Signals
Expected binary output confirms the semicolon remained part of the string literal.
