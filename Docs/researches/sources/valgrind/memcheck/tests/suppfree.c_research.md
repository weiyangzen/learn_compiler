# Research: sources/valgrind/memcheck/tests/suppfree.c

## Purpose

`suppfree.c` constructs predictable double-free stack traces for suppression tests. It provides both an always-triggered double free and an optional second double free whose top-level function name is intended to match a targeted suppression.

## Important APIs/Data Structures

- `ddd(char *x)` frees the same pointer twice and is the actual error site.
- `ccc`, `bbb`, and `aaa` form a stable call chain into `ddd`.
- `ok_to_suppress_double_free_from_this_fun(char *y)` wraps `aaa(y)` with a descriptive function name for suppression matching.
- `main(int argc, char **argv)` allocates two 10-byte blocks and chooses which double-free paths to execute.

## Control Flow

`main()` allocates `x` and `y`. If any command-line argument is present, it calls `ok_to_suppress_double_free_from_this_fun(y)`, producing a double-free stack that includes that function. It always calls `aaa(x)`, producing another double-free through `aaa -> bbb -> ccc -> ddd`. The program then exits normally.

## Dependencies

The source depends only on `<stdlib.h>` for `malloc` and `free`. The meaningful external dependency is Memcheck's ability to report invalid frees with stable call stacks.

## Integration Points

This test integrates with Memcheck suppression files and expected-output filters. Function names are intentionally simple and layered so suppression patterns can match either the common `ddd` site or the more specific wrapper path.

## Risks

Compiler inlining could collapse the intended stack frames unless the build settings preserve them sufficiently; this file does not mark the helper functions `noinline`. The optional `argc > 1` path means the test definition must pass the expected arguments when validating suppression behavior for the named wrapper. Because both pointers are double-freed, expected diagnostics must distinguish suppressed versus unsuppressed cases.

## Test/Build Signals

Successful build produces a tiny C executable. Under Memcheck, the unsuppressed run should report the double free from the `aaa` path; with an argument and an appropriate suppression, the wrapper-originated double free should be hidden while the other remains visible. Normal process exit status is zero.
