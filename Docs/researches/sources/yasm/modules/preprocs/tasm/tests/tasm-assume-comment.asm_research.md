# Research: sources/yasm/modules/preprocs/tasm/tests/tasm-assume-comment.asm

## Purpose
Tests TASM-compatible handling of `assume` directives followed by comments.

## Important APIs/Data Structures
Uses `assume cs:code,ds:code,es:code`, `assume ds:code,es:code; close comment`, and `assume fs:code,gs:code`.

## Control Flow
In TASM mode, the preprocessor should parse segment assumptions while respecting semicolon comments, including a comment adjacent to an operand.

## Dependencies
Depends on TASM branches in the NASM preprocessor, particularly assume/comment parsing and segment register tracking.

## Integration Points
Run by `tasmpp_test.sh` with `-p tasm`.

## Risks
Comment stripping and token joining differ between NASM and TASM compatibility; regressions can alter emitted code or assumptions.

## Test/Build Signals
Expected `.hex` output validates that the fixture assembles as intended under TASM preprocessing.
