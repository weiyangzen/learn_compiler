# Research: sources/newlib-cygwin/config/progtest.m4

## Purpose

`progtest.m4` provides a program search macro that accepts a candidate only if a caller-supplied test succeeds. Gettext uses it to distinguish GNU message tools from incompatible tools with the same names.

## Important APIs and Data Structures

- `AM_PATH_PROG_WITH_TEST(VARIABLE, PROG-TO-CHECK-FOR, TEST, [VALUE-IF-NOT-FOUND], [PATH])` is the only macro.
- It caches results in `ac_cv_path_VARIABLE`.
- It substitutes the requested `VARIABLE`.

## Control Flow

The macro determines the path separator, creates a small executable file to decide whether `test -x` is usable, extracts the first word of the program command, and scans either PATH or a supplied search path. Each executable candidate is accepted only if the caller's test command succeeds. If no candidate is found and a default value is supplied, that value is used.

## Dependencies

It depends on shell PATH handling, executable suffixes, temporary file creation, and the caller-provided test expression using `ac_dir` and `ac_word`.

## Integration Points

`po.m4` uses this macro for `msgfmt`, `xgettext`, and `msgmerge` capability checks. Other gettext-era macros can use it when program name alone is not enough.

## Risks

The caller's test runs during configure and must be safe, portable, and correctly quoted. Cache variables are keyed only by output variable name, so changing the test without clearing cache can retain a stale path. Program names with arguments are only handled by extracting the first word for the search.

## Test and Build Signals

Configure output should report either the accepted program path or `no`. For gettext, incompatible system tools should be ignored and replaced by `:` or a GNU-compatible program.
