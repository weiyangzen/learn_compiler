# Research: sources/valgrind/none/tests/linux/stack-overflow.c

## Purpose
This compact test intentionally causes stack overflow through infinite recursion. The comment says there should be a user message about the overflow and keeps the overflowing line single-line for unambiguous source reporting.

## Important APIs/data structures
There are no external APIs beyond `main()`. The local `volatile int arr[1000]` forces stack consumption on each recursive call.

## Control flow
`main()` allocates the volatile array and immediately calls `main(arr[argc%2], 0)`. The recursive argument expression prevents trivial optimization and varies the next `argc` from stack contents until the process exhausts stack space.

## Dependencies
The file depends on normal C stack allocation and process stack limits. It is test-harness oriented because the expected behavior is diagnostic output on overflow rather than normal return.

## Integration points
The integration point is Valgrind's stack growth and stack-overflow diagnostic path. The one-line body helps map the overflow report to a deterministic source line.

## Risks
The program never completes normally. Compiler optimization settings could affect recursion shape, though the volatile array is intended to preserve stack growth.

## Test/build signals
Build is trivial C. Runtime success is an expected stack-overflow termination with the user-facing overflow message; returning 0 would be unexpected.
