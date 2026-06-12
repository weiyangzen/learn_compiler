# Research: sources/newlib-cygwin/newlib/libc/stdlib/getopt.c

## Purpose

`getopt.c` implements `getopt`, `getopt_long`, `getopt_long_only`, and reentrant variants for command-line option parsing when the platform does not provide its own implementation.

## Important APIs/Data Structures

- Global API/state: `getopt`, `getopt_long`, `getopt_long_only`, `optarg`, `optind`, `opterr`, and `optopt`.
- Reentrant API: `__getopt_r`, `__getopt_long_r`, and `__getopt_long_only_r` operate on `struct getopt_data`.
- `struct option` and `GETOPT_ORDERING_T` drive long-option matching and non-option ordering behavior.

## Control Flow

`getopt_internal()` initializes parser state, selects `PERMUTE`, `RETURN_IN_ORDER`, or `REQUIRE_ORDER` from `optstring` and `POSIXLY_CORRECT`, skips or permutes non-options, detects long options, resolves exact and ambiguous matches, consumes required or optional arguments, and reports errors as `?` or `:`. Public functions copy global state into a `getopt_data` object, call the internal parser, then write state back; reentrant variants use caller-supplied state directly.

## Dependencies

`stdio.h` is used for compact diagnostic output, `stdlib.h` for `getenv`, `string.h` for comparisons, and `getopt.h` for public types and constants. Environment behavior depends on `getenv("POSIXLY_CORRECT")`.

## Integration Points

This file supplies libc command-line parsing for applications and tools. It mutates `argv` in permuting mode, so it integrates directly with the caller's argument vector rather than copying it. Long-option return semantics are coordinated with `getopt.h`'s `struct option` fields.

## Risks

- Permutation changes the order of `argv`, which callers may not expect.
- Ambiguous long-option prefixes and optional arguments have many compatibility-sensitive edge cases.
- Global state is not thread-safe; callers needing concurrency must use the reentrant variants.
- Diagnostics intentionally avoid `fprintf`, so message formatting changes should be checked carefully.

## Test/Build Signals

Tests should cover short clusters, required and optional arguments, missing arguments with and without leading `:`, `--`, long options with `=`, ambiguous long prefixes, `getopt_long_only`, `POSIXLY_CORRECT`, `+`/`-` optstring ordering, argv permutation, and reentrant state isolation.
