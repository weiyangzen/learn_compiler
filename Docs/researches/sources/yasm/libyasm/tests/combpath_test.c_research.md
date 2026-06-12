# Research: sources/yasm/libyasm/tests/combpath_test.c

## Purpose

`combpath_test.c` validates Yasm path-combination helpers for Unix and Windows path rules.

## Important APIs/Data Structures

`Test_Entry` stores a function pointer (`yasm__combpath_unix` or `yasm__combpath_win`), `from` path, `to` path, and expected output. The table covers relative paths, absolute roots, duplicate separators, `..`, mixed slash styles, and Windows drive prefixes.

## Control Flow

`main()` iterates the table, calls the selected combiner, compares the allocated output with the expected string, frees it, prints progress characters, and exits failure if any case mismatches.

## Dependencies

The test includes `libyasm/file.h` and `libyasm/coretype.h`, plus standard C headers. `Makefile.inc` links it against `libyasm.a`.

## Integration Points

Path combining is used by file/include handling, so this test protects cross-platform include path resolution.

## Risks

Windows drive-relative paths such as `g:file2.ext` and mixed slash normalization are easy to over-normalize. The Unix cases intentionally preserve some unresolved `..` segments.

## Test and Build Signals

Success prints all dots and a `100%` summary for the number of table entries. Failure messages identify the combiner, inputs, expected output, and actual output.
