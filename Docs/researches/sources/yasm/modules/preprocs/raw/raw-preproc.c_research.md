# Research: sources/yasm/modules/preprocs/raw/raw-preproc.c

## Purpose
Implements the `raw` preprocessor, which deliberately performs no macro or include preprocessing and simply streams source lines to the assembler.

## Important APIs/Data Structures
`yasm_preproc_raw` stores the base module, input `FILE`, linemap, and diagnostic sink. `yasm_raw_LTX_preproc` exposes module callbacks. `BSIZE` is the initial line buffer size.

## Control Flow
`raw_preproc_create` opens the input file or uses `stdin`. `raw_preproc_get_line` reads with `fgets`, doubles the buffer as needed until a full line is read, strips line endings, and returns the line. Other preprocessor operations are no-ops, and `raw_preproc_get_included_file` always returns zero.

## Dependencies
Depends on Yasm core APIs for module definitions, allocation, errors, linemap propagation, and file opening behavior.

## Integration Points
Registered as module keyword `raw`, used by tests with `-r raw`. The assembler consumes returned lines as if preprocessing were disabled.

## Risks
`raw_preproc_destroy` frees the wrapper but does not close the input `FILE`, unlike the NASM wrapper; this may be intentional or a leak risk depending on ownership expectations. Long-line reading must preserve pointer offsets after reallocation.

## Test/Build Signals
`raw/tests/longline.asm` and `rawpp_test.sh` validate that long raw lines are accepted and no preprocessing side effects occur.
