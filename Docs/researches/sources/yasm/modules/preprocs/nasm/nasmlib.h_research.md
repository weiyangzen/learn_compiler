# Research: sources/yasm/modules/preprocs/nasm/nasmlib.h

## Purpose
Declares NASM compatibility utility functions and maps NASM allocation/string helper names onto Yasm utility APIs.

## Important APIs/Data Structures
Macros map `nasm_malloc`, `nasm_realloc`, `nasm_free`, `nasm_strdup`, `nasm_strndup`, `nasm_stricmp`, and `nasm_strnicmp`. Function declarations cover integer parsing, character-constant parsing, NASM source file/line state, quoting, and string concatenation.

## Control Flow
The header has no runtime flow, but its macros control all NASM imported-code allocation behavior by redirecting to Yasm checked allocators.

## Dependencies
Consumers need Yasm allocation and string helper declarations in scope. Integer parsing declarations require `yasm_intnum`.

## Integration Points
Included by `nasm-pp.c`, `nasmlib.c`, and `nasm-preproc.c`. It is the compatibility layer that lets NASM-origin code use NASM helper names inside Yasm.

## Risks
`nasm_free` differs depending on `WITH_DMALLOC`, and without that mode maps directly to `yasm_xfree`; callers must not depend on NULL-tolerant free unless the underlying Yasm wrapper supports it. The mutable-string assumptions of declared functions are not encoded in types.

## Test/Build Signals
Compilation validates macro mappings. Numeric and source-location behavior is indirectly tested by NASM preprocessor fixtures.
