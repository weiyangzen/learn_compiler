# Research: sources/yasm/modules/preprocs/raw/tests/longline.asm

## Purpose
Tests that the raw preprocessor can pass through a very long line without truncation.

## Important APIs/Data Structures
Contains one long label made of many `a` characters ending in `:`.

## Control Flow
The raw preprocessor reads and strips the newline, then returns the long label line unchanged to the assembler.

## Dependencies
Depends on dynamic buffer growth in `raw_preproc_get_line` and assembler acceptance of long labels.

## Integration Points
Run by `rawpp_test.sh` and compared with `longline.hex`.

## Risks
Buffer growth or pointer arithmetic regressions can truncate the label or corrupt memory. The raw preprocessor should not macro-expand or alter the line.

## Test/Build Signals
Expected `.hex` output validates successful assembly with the long label present.
