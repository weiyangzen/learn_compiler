# Research: sources/nasm/nasmlib/alloc.c

## Purpose
Provides NASM's fail-fast allocation and string duplication helpers, centralizing out-of-memory behavior and last-allocation string size tracking.

## Important APIs/Data Structures
Exports `_nasm_last_string_size`, `nasm_alloc_failed`, `nasm_malloc`, `nasm_calloc`, `nasm_zalloc`, `nasm_realloc`, `nasm_free`, `nasm_strdup`, `nasm_strndup`, `nasm_strcat`, and `nasm_strcatn`.

## Control Flow
Allocation wrappers normalize zero-sized allocations to at least one byte, call system allocation routines, and report fatal allocation failure. String helpers compute lengths, allocate exact buffers, copy content, and update `_nasm_last_string_size`.

## Dependencies
Depends on `compiler.h`, `nasmlib.h`, `error.h`, `alloc.h`, and standard allocation/string functions.

## Integration Points
Used across NASM as the preferred allocation API. `nasm_last_string_size()` consumers rely on `_nasm_last_string_size` after duplication or formatting operations.

## Risks
The global last-string-size value is mutable shared state and not thread-safe. `nasm_strcatn` requires a NULL sentinel and will overrun argument scanning if omitted.

## Test/Build Signals
Unit coverage should check zero-size behavior, concatenation output, and fatal paths via allocation fault injection. Build signal is broad because most modules include these wrappers.
