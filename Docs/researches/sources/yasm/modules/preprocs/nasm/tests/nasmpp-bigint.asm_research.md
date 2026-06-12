# Research: sources/yasm/modules/preprocs/nasm/tests/nasmpp-bigint.asm

## Purpose
Verifies that the NASM preprocessor can compare large integer literals in `%if`.

## Important APIs/Data Structures
Uses two hexadecimal constants larger than common 32-bit ranges and emits `db 0` when the comparison succeeds.

## Control Flow
The preprocessor parses both constants into `yasm_intnum`, evaluates `>`, and conditionally emits one byte.

## Dependencies
Depends on `nasm_readnum`, `ppscan`, `nasm_evaluate`, and Yasm integer arithmetic.

## Integration Points
Part of `nasmpp_test.sh` and expected to match `nasmpp-bigint.hex`.

## Risks
Regressions to host-width integer conversion or signedness handling would break this case. Conditional expression parsing must keep full precision.

## Test/Build Signals
Expected binary output confirms the true branch was emitted.
