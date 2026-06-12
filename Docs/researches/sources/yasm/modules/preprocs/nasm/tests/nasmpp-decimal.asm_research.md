# Research: sources/yasm/modules/preprocs/nasm/tests/nasmpp-decimal.asm

## Purpose
Tests `%assign`, context-local variables, `%rep`, and token concatenation involving decimal macro values.

## Important APIs/Data Structures
Defines `testConcat`, uses `%push ctx`, `%assign %$x 0`, `%rep 8`, `mm%$x`, and `%pop`.

## Control Flow
The macro initializes a context-local counter, repeats eight times, emits `movd eax, mmN`, and increments the counter each iteration.

## Dependencies
Depends on context stack handling, local macro lookup, numeric assignment, `%rep` expansion, and final local-token detokenization in the NASM preprocessor.

## Integration Points
Run by the NASM preprocessor test harness and compared with `nasmpp-decimal.hex`.

## Risks
The case is sensitive to when `%$` locals are expanded and how adjacent identifier/number tokens are concatenated. Context cleanup must occur after `%pop`.

## Test/Build Signals
The expected `.hex` output validates eight correct `movd` encodings.
