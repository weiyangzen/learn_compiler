# Research: sources/valgrind/none/tests/s390x/tr.c

## Purpose
Tests the `tr` translate instruction by converting bytes in a buffer through uppercase and lowercase translation tables. It covers zero-length execution and multiple nonzero lengths.

## Important APIs/Data Structures
Global `buff[40]` holds mutable input/output. Function `tr(codepage, addr, len)` uses `larl` and `ex` to execute `tr` with dynamic length. `run_test()` prints the translated string.

## Control Flow
`main()` runs zero-length cases, then seeds `buff` with lowercase, uppercase, and digit strings and translates with `touppercase` or `tolowercase` tables.

## Dependencies
Depends on `<stdio.h>`, `<stdlib.h>`, `<asm/types.h>`, `<stdint.h>`, `<string.h>`, and local `table.h` for the 256-byte translation tables.

## Integration Points
Integrates with s390x string/translation instruction coverage and validates Valgrind support for `ex`-modified string instruction lengths.

## Risks
The `srcaddr` parameter in `run_test()` is unused; the test always translates global `buff`. Correct behavior depends on `ex` length encoding and table-byte indexing.

## Test/Build Signals
Passing output consists of exact `the translated string is ...` lines. Build success requires assembler support for `tr`, `larl`, and `ex`.
