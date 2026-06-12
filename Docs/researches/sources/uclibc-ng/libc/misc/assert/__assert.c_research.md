# Research: sources/uclibc-ng/libc/misc/assert/__assert.c

## Purpose

`__assert.c` implements uClibc-ng's assertion failure hook. It formats the failed expression, source file, line, function, and program name to `stderr`, then aborts the process.

## Important APIs/Data Structures

- Public/internal API: `void __assert(const char *assertion, const char *filename, unsigned int linenumber, const char *function)`.
- Guard state: static `smallint in_assert` prevents recursive assertion printing.
- Output uses `fprintf(stderr, ...)` and `__uclibc_progname`.
- Termination uses `abort()`.

## Control Flow

The function checks `in_assert`; on first entry it marks assertion handling active, prints the diagnostic to `stderr`, substitutes `?function?` when no function name is available, and then calls `abort` unconditionally. Reentrant calls skip printing and still abort.

## Dependencies

It depends on `<stdio.h>`, `<stdlib.h>`, `<unistd.h>`, `and <assert.h> for the prototype while forcing assertions enabled by undefining NDEBUG`.

## Integration Points

It is called by the `assert` macro expansion in uClibc headers and exported with hidden libc visibility for internal use.

## Risks

The diagnostic path uses stdio, so it can interact poorly with corrupted stdio state or assertion failures inside stdio itself; the recursion guard limits repeated output but does not make the path async-signal-safe.

## Test/Build Signals

Build signal is `libc_hidden_def(__assert)`. Runtime tests can trigger a failing `assert` and verify stderr format and abnormal termination; recursion behavior is harder to test safely.
