# Research: sources/ninja/src/getopt.c

## Purpose

Provides a bundled public-domain implementation of `getopt`, `getopt_long`, and `getopt_long_only` for platforms lacking compatible option parsing.

## Important APIs/Data Structures

Defines global `optarg`, `optind`, `opterr`, `optopt`, enum `GETOPT_ORDERING_T`, and internal helpers `reverse_argv_elements`, `permute`, `is_option`, and `getopt_internal`.

## Control Flow

`getopt_internal` initializes scanning state, selects ordering from optstring or `POSIXLY_CORRECT`, handles `--`, permutes non-options when needed, resolves long options and short options, consumes required or optional arguments, and returns option values or error codes.

## Dependencies

Depends on stdio, stdlib, string, and `getopt.h`.

## Integration Points

Supports Ninja command-line parsing on portability targets where system getopt behavior is unavailable or inconsistent.

## Risks

Uses global mutable state and static `optwhere`, so callers must reset `optind` appropriately and cannot parse independently in parallel. Long option prefix matching can report ambiguity.

## Test/Build Signals

Build signal is successful compile on target platforms; behavioral coverage likely comes from higher-level CLI parsing rather than this file directly.
