# Research: sources/newlib-cygwin/winsup/testsuite/libltp/lib/str_to_bytes.c

## Purpose
This file converts human-readable byte strings such as `1k`, `4M`, or `2g` into numeric byte counts for tests and utilities.

## Important APIs and Data Structures
- `str_to_bytes(char *s)` returns `int`.
- `str_to_lbytes(char *s)` returns `long`.
- `str_to_llbytes(char *s)` returns `long long`.
- Multipliers include `b`, `k`, `K`, `m`, `M`, `g`, and `G`; uppercase forms multiply by `sizeof(long)` or `sizeof(long long)` depending on function.
- `B_MULT` is platform-selected from `BSIZE`, `BBSIZE`, `DEV_BSIZE`, or Cygwin `S_BLKSIZE`.

## Control Flow
Each function uses `sscanf` to parse a floating-point number, one optional multiplier character, and one junk character. Zero conversions or extra trailing characters return `-1`. With no multiplier, the parsed number is cast to the return type. With a multiplier, a switch applies the correct scale or returns `-1` for unknown suffixes.

## Dependencies
- `<stdio.h>` and `<sys/param.h>`.
- On Cygwin, `<sys/stat.h>` for `S_BLKSIZE`.
- Local `str_to_bytes.h`.

## Integration Points
Tests can accept compact size parameters in command-line options or data files and normalize them into byte counts. The three return-width variants let callers pick the numeric capacity they need.

## Risks
- Documentation mentions tera support, and `T_MULT` is defined, but no `t`/`T` cases exist.
- `float` parsing in the `int` and `long` variants can lose precision for large inputs.
- Negative values are not rejected despite comments saying positive values are assumed.
- The `int` variant overflows silently for large sizes.

## Test/Build Signals
- A `UNIT_TEST` main prints conversion results for all three functions.
- Build depends on a platform macro path that defines `B_MULT`; unsupported platforms could leave it undefined.
