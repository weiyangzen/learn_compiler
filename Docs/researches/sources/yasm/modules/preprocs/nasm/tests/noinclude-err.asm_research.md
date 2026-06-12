# Research: sources/yasm/modules/preprocs/nasm/tests/noinclude-err.asm

## Purpose
Verifies diagnostics for a missing NASM `%include` file.

## Important APIs/Data Structures
Contains `%include "doesnotexist.inc"`.

## Control Flow
The preprocessor attempts include-file resolution and should report an include/open error instead of continuing silently.

## Dependencies
Depends on include directive parsing, quote handling, file opening, and Yasm error propagation.

## Integration Points
Run by the NASM test harness with expected diagnostics in `noinclude-err.errwarn`.

## Risks
Search path changes or diagnostic wording changes can break the expected `.errwarn`. Dependency scanning paths also touch include handling.

## Test/Build Signals
Passing requires expected nonzero error output and no crash.
