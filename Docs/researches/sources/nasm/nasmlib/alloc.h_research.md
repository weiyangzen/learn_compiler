# Research: sources/nasm/nasmlib/alloc.h

## Purpose
Private allocation support header declaring allocation failure handling and pointer validation for NASM allocation wrappers.

## Important APIs/Data Structures
Declares `nasm_alloc_failed`, defines `validate_ptr`, and declares `_nasm_last_string_size`. `validate_ptr` returns non-NULL pointers or invokes the fatal allocator path.

## Control Flow
The inline `validate_ptr` checks a pointer from allocation/reallocation, calls `nasm_alloc_failed` on NULL, and returns the original pointer otherwise.

## Dependencies
Depends on `compiler.h` for annotations such as `fatal_func` and `pure_func`.

## Integration Points
Included by `alloc.c` and `asprintf.c` to share fatal allocation behavior and the last-string-size state.

## Risks
Because `validate_ptr` assumes NULL means allocation failure, callers should not use it for APIs where NULL is a legitimate non-error result.

## Test/Build Signals
Compile users with warnings enabled to ensure annotations and `_nasm_last_string_size` visibility match declarations. Fault injection can verify failure path dispatch.
