# Research: sources/valgrind/tests/arch_test.c

## Purpose
This small probe reports whether the configured Valgrind build supports a requested architecture, accounting for primary and selected secondary architectures.

## Important APIs/Data Structures
The main data structure is the `all_archs` string array. The core API is `static Bool go(char *arch)`, which maps compile-time `VGP_*` and `VGA_SEC_*` macros to accepted architecture names. `main` returns status codes 0, 1, 2, or 3.

## Control Flow
`main` validates one argument, calls `go`, then distinguishes a known-but-not-current architecture from an unknown name by scanning `all_archs`.

## Dependencies
Depends on C library `stdio`, `stdlib`, `string` and Valgrind platform macros injected by the build configuration.

## Integration Points
Used by scripts such as `platform_test` and by regression test predicates that need to skip or select tests by architecture.

## Risks
Adding a new Valgrind architecture requires updating both `all_archs` and `go`; missing either changes skip behavior. Secondary-architecture support must stay aligned with configure options.

## Test/Build Signals
Build signal is successful compilation under each configured platform. Runtime signal is its documented exit code for known matching, known non-matching, unknown, and usage-error inputs.
