# Research: sources/newlib-cygwin/newlib/libm/test/string.c

## Purpose

`string.c` is a libc string and memory routine regression suite integrated into the Newlib test harness. Its `test_string` entry point checks comparison, copy, concatenation, search, tokenization, memory, and BSD compatibility routines against fixed expectations.

The file is not a vector table. It is hand-written procedural coverage using two local scratch buffers and harness callbacks for function labels and line accounting.

## Important APIs and Data Structures

- `#include "test.h"` provides `newfunc` and `line`.
- `<string.h>` supplies the standard string and memory APIs under test.
- `<errno.h>` is included for the disabled `strerror` block.
- `const char *it` stores the current routine name used in diagnostics.
- `int errors` counts local string-test failures, separate from the global `inacc` counter used elsewhere.
- `static char one[50]` and `static char two[50]` are reusable test buffers.
- `check(thing)` wraps `checkit(thing, __LINE__)` for boolean assertions.
- `equal(a, b)` wraps `funcqual(a, b, __LINE__)` for string equality checks.

## Control Flow

`test_string` runs a fixed sequence of subtests. Before each group it assigns `it` to the routine name, then calls `check` or `equal` with expected conditions. The helpers call `newfunc(it)` and `line(l)` so the shared harness reports progress by function and source line.

Covered enabled groups include `strcmp`, `strcpy`, `strcat`, `strncat`, `strncmp`, `strncpy`, `strlen`, `strchr`, `index`, `strrchr`, `rindex`, `strpbrk`, `strstr`, `strspn`, `strcspn`, `strtok`, `memcmp`, `memchr`, `memcpy`, `memset`, `bcopy`, `bzero`, and `bcmp`. The `memmove`, `memccpy`, and `strerror` sections are present but disabled with `#if 0`.

## Dependencies

- Shared harness functions declared by `test.h`.
- Standard C string/memory APIs from `<string.h>`.
- BSD compatibility APIs `index`, `rindex`, `bcopy`, `bzero`, and `bcmp`.
- The diagnostic behavior of `newfunc` and `line` from the listed harness files.

No unlisted implementation files were researched.

## Integration Points

`test_string` is declared in `test.h` and called by `main` in `test.c` unless the `-nostrin` option disables it. The suite contributes to the global tested-function count by calling `line`, but its failed `checkit` path increments the local `errors` counter instead of `inacc`.

The routine label in `it` is pushed into the shared harness with `newfunc`, so output groups are attributed to the specific string or memory API being tested.

## Risks

- `funcqual` returns only when both pointers are `NULL`; if exactly one argument is `NULL`, it calls `strcmp` and may crash. Enabled call sites appear to avoid that case.
- `checkit` increments `errors`, not `inacc`, so the final `test.c` error summary may not include these failures.
- BSD functions such as `index`, `rindex`, `bcopy`, `bzero`, and `bcmp` may be unavailable or differently declared on strict targets.
- The disabled `memmove`, `memccpy`, and `strerror` blocks mean those behaviors are not tested by this file as compiled.
- Fixed 50-byte buffers assume all test strings remain small.

## Test and Build Signals

Build success requires declarations or accepted implicit declarations for all enabled routines. Runtime success is no `string.c:<line>` diagnostics during `test_string`. Progress and counts are visible through `line`, while local failures accumulate in `errors`.
