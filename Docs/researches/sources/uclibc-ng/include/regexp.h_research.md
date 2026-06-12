# Research: sources/uclibc-ng/include/regexp.h

## Purpose

`regexp.h` provides a withdrawn SysV/X/Open regular-expression compatibility interface by mapping its `compile` function onto the POSIX regex engine.

## Important APIs and Data Structures

The header requires caller-defined macros `INIT`, `GETC`, `PEEKC`, `UNGETC`, `RETURN`, `and ERROR. Unless __DO_NOT_DEFINE_COMPILE is set`, `it defines a compile function that stores a regex_t inside the caller-provided expression buffer. Legacy loc1`, `loc2`, `step`, `and advance` declarations are disabled.

## Control Flow

`compile` reads pattern characters until EOF, NUL, or newline; grows a temporary alloca buffer; aligns `expbuf` for `regex_t`; calls `regcomp(REG_NEWLINE)`; maps POSIX errors to historical numeric errors; then returns through the caller's macro.

## Dependencies

Dependencies are `<features.h>`, `<alloca.h>`, `<regex.h>`, `<stdlib.h>`, `and <string.h>`.

## Integration Points

It integrates with old SysV source that includes `<regexp.h>` and expects to provide macro-based input/output hooks.

## Risks

Risks are high because the interface is obsolete, macro-dependent, and defines a function in the including translation unit. Buffer alignment/size mistakes and alloca growth behavior can cause subtle failures.

## Test and Build Signals

Signals are compiling a minimal legacy-style include with all required macros and exercising compile success plus representative mapped error paths.
