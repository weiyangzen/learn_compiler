# Research: sources/yasm/modules/preprocs/yapp/tests/include.asm

## Purpose
Tests YAPP handling of `%include` tokens and line directive behavior around included source paths.

## Important APIs/Data Structures
Contains two `%include "./modules/preprocs/yapp/tests/raw.asm"` directives between ordinary `mov` instructions.

## Control Flow
YAPP sees include directives and marks that a line directive is needed; actual include hook behavior is limited in `yapp-preproc.c`, so the expected `.pre` captures supported output semantics.

## Dependencies
Depends on lexer recognition of `INCLUDE` and `LINE`, source file tracking, and `append_token(LINE, ...)`.

## Integration Points
Run by `yapp_test.sh`, which rewrites `./` paths through `${srcdir}` before invoking `./yasm -e -r yapp -`.

## Risks
YAPP's module include callbacks are TODO, so include semantics may be incomplete or harness-dependent. Path normalization in the test script can affect expected output.

## Test/Build Signals
Comparison to `include.pre` validates current include-token and line-directive behavior.
