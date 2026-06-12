# Research: sources/valgrind/drd/drd_darwin_intercepts.c

## Purpose
`drd_darwin_intercepts.c` suppresses false race reports from Darwin's lazy shared-library binding machinery. It wraps `dyld::fastBindLazySymbol()` because that path uses self-modifying code and data accesses internal to the dynamic loader.

## Important APIs/Data Structures
The single wrapper is `VG_WRAP_FUNCTION_ZZ(dyld, ZuZZN4dyld18fastBindLazySymbolEPP11ImageLoaderm)`. It uses `OrigFn`, `VALGRIND_GET_ORIG_FN`, `CALL_FN_W_WW`, and the public DRD macro `ANNOTATE_IGNORE_READS_AND_WRITES_BEGIN/END`.

## Control Flow
The wrapper obtains the original dyld function, disables read/write recording for the current thread through DRD annotations, calls the original function, re-enables recording, and returns the original result.

## Dependencies
It depends on Valgrind client request and redirection support, `drd.h` annotation macros, and Darwin dyld symbol naming. It includes `<stdint.h>` and `<stdio.h>` for the wrapper signature environment.

## Integration Points
The annotation macros emit public DRD client requests handled by `drd_clientreq.c`, which toggles per-thread load/store recording. This complements section-based relocation suppression in `drd_main.c`.

## Risks
The wrapper is tightly coupled to a mangled dyld symbol name and signature. If Darwin changes the lazy-binding implementation or symbol name, the intercept can stop applying. Suppression must be balanced; missing the end request would hide real races in subsequent client code.

## Test/Build Signals
Darwin builds validate symbol wrapping syntax. Runtime signal is absence of spurious races during first calls into lazily bound shared-library functions, while normal race detection resumes after the wrapper exits.
