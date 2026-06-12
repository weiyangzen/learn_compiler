# Research: sources/valgrind/memcheck/tests/varinfo3.c

## Purpose

`varinfo3.c` validates Memcheck variable-location identification across static versus non-static and local versus global storage. It targets initialised and uninitialised global arrays and static/nonstatic local arrays.

## Important APIs/Data Structures

- `croak(void *aV)` creates the intentional undefined-byte diagnostic.
- Global arrays: `static_global_def`, `nonstatic_global_def`, `static_global_undef`, and `nonstatic_global_undef`.
- `foo()` declares corresponding static and automatic local arrays, both initialised and uninitialised.
- `bar(char *p1, char *p2, char *p3, char *p4)` receives local-array addresses and calls `croak()` on them, adding a call-frame boundary.

## Control Flow

`main()` calls `foo()`. `foo()` first calls `croak()` at offsets into the four global arrays. It then passes offsets into the four local arrays to `bar()`, and `bar()` calls `croak()` on each pointer. The split between `foo()` and `bar()` checks whether Memcheck can still describe the original variable for passed stack/global addresses.

## Dependencies

The file uses standard headers and `memcheck/memcheck.h`. It depends on debug information and expected-output filtering; comments note that some compiler-generated suffixes for static locals are filtered by a special `filter_varinfo3`.

## Integration Points

This is part of the Memcheck varinfo suite for zero-biased executables. It probes symbol visibility, static storage names, local static names, and stack-variable descriptions across an extra function call.

## Risks

Compiler-dependent names for local static objects can include numeric suffixes, making output filters necessary. Automatic uninitialised arrays are used only as storage targets, but their debug descriptions may be optimized away if built with high optimization. Static and non-static symbol visibility can vary by toolchain and object format.

## Test/Build Signals

With debug info, Memcheck should emit eight intentional variable-info diagnostics: four for global arrays and four for local/static arrays. Expected output should normalize compiler suffixes where needed. The process should exit zero after `foo()` completes.
