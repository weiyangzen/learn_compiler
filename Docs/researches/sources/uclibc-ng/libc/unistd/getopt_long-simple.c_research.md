# Research: sources/uclibc-ng/libc/unistd/getopt_long-simple.c

## Purpose

Provides a small `getopt_long` and `getopt_long_only` wrapper for builds without full GNU getopt.

## Important APIs/Data Structures

Implements static `__getopt_long` over `struct option`, `optind`, `optarg`, and fallback `getopt`.

## Control Flow

The function recognizes `--long` or long-only names, matches exact option names with optional `=value`, handles required arguments, sets `flag` or returns `val`, and falls back to short `getopt` when no long option matches.

## Dependencies

Depends on `<stddef.h>`, `<getopt.h>`, and `<stdio.h>`.

## Integration Points

Integrated when simple long-option support is enabled with SUSv3 getopt rather than full GNU getopt.

## Risks

It is intentionally simpler than GNU getopt_long; ambiguous abbreviations and edge cases may differ.

## Test/Build Signals

Signals are tests for long options with no/required arguments, `--unknown`, long-only mode, and short fallback.
