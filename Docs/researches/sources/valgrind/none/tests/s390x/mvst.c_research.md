# Research: sources/valgrind/none/tests/s390x/mvst.c

## Purpose
`mvst.c` tests Move String (`MVST`) single-step and loop-until-complete behavior.

## Important APIs/Data Structures
Helpers `mvst` and `mvst_full` execute `mvst` using register 0 as the end-of-string byte. Global `buffer`, `bigbuf`, and `target` provide short and long source/destination cases.

## Control Flow
`main` copies a short null-terminated buffer once, copies a large buffer using `mvst_full` looping on overflow (`jo`), then tests modifying a short value through a zero-byte source. It prints condition codes and resulting strings.

## Dependencies
It includes `test.h` for `get_cc`, uses s390x inline assembly, and relies on standard string storage.

## Integration Points
This standalone none-tool test targets Valgrind string-instruction state across partial completion.

## Risks
The full-copy loop depends on condition-code overflow behavior. The final short-value print interprets raw bytes as a C string and is endian-sensitive.

## Test/Build Signals
Successful execution prints `CC:` lines and copied strings. Build requires `test.h` and `mvst` assembler support.
