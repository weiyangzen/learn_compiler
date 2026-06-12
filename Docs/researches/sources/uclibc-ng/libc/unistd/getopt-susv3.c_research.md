# Research: sources/uclibc-ng/libc/unistd/getopt-susv3.c

## Purpose

Provides a compact SUSv3-compliant `getopt` implementation used when GNU getopt is disabled.

## Important APIs/Data Structures

Defines globals `opterr`, `optind`, `optopt`, and `optarg`, and implements short-option parsing including required/optional behavior from `optstring`.

## Control Flow

The parser tracks position inside grouped short options, advances `optind`, sets `optarg` for arguments, handles reset when `optind == 0`, prints diagnostics when enabled, and returns option chars, `?`, `:`, or `-1`.

## Dependencies

Depends on `<unistd.h>`, `<string.h>`, `<stdio.h>`, and `<getopt.h>`.

## Integration Points

Integrated via `Makefile.in` when `UCLIBC_HAS_GNU_GETOPT` is disabled and optionally with simple long-option support.

## Risks

Behavior differences from GNU getopt are intentional but user-visible; option permutation and diagnostic wording can affect applications.

## Test/Build Signals

Signals are parser tests for grouped options, missing args, `:` leading optstring, `--`, reset, and non-option handling.
