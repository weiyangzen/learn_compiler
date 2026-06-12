# Research: sources/valgrind/memcheck/tests/x86-freebsd/scalar_arg_check.c

## Purpose

`scalar_arg_check.c` tests x86 FreeBSD syscall argument tracing/checking for an eight-argument syscall, specifically `sendfile`.

## Important APIs/Data Structures

The source includes `../freebsd/scalar.h` and uses the `SY()` macro with `SYS_sendfile` and argument values 101 through 108. It also writes `x0 = 0`, a symbol expected from the included scalar harness.

## Control Flow

`main()` invokes the scalar syscall macro once and then clears `x0`. The included harness likely supplies syscall wrappers and global variables used to produce traceable scalar argument output.

## Dependencies

It depends entirely on the local FreeBSD scalar harness header outside this listed file's contents and on FreeBSD syscall numbering for `SYS_sendfile`.

## Integration Points

It pairs with `filter_arg_check`, which extracts and normalizes the verbose sendfile syscall trace for expected-output comparison.

## Risks

The test is ABI-specific: the comments in the filter note that one 64-bit argument is formed from two 32-bit arguments, affecting expected output. Changes in `scalar.h` or syscall printing format can break it.

## Test/Build Signals

Success is filtered output showing the intended sendfile argument values and no unrelated syscall noise. Build success confirms the FreeBSD scalar harness is available.
