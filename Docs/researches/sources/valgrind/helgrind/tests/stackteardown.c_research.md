# Research: sources/valgrind/helgrind/tests/stackteardown.c

## Purpose
This test simulates a detached thread unmapping its own stack before exiting, modeled after Android bionic behavior. It verifies Helgrind can tolerate abrupt stack teardown during thread exit.

## Important APIs/Data Structures
Global `stack` and `sz` define a manually mapped stack. `_exit_with_stack_teardown()` is implemented in inline assembly for x86, amd64, and ARM Linux, or as a no-op fallback.

## Control Flow
`main()` allocates a 64 KiB stack with `mmap`, sets it on a pthread attribute, starts `child_fn`, and sleeps. The child detaches itself and calls `_exit_with_stack_teardown`, which unmaps the stack and performs the raw `exit` syscall on supported platforms.

## Dependencies
It depends on `mmap`, pthread attributes, Linux syscall numbers, Valgrind config macros, and platform-specific assembly.

## Integration Points
This test stresses Helgrind's thread-exit and stack-unwinding path when the client stack disappears before normal pthread cleanup.

## Risks
Platform-specific assembly is fragile and only implemented for selected Linux architectures. On unsupported platforms the fallback does not actually tear down the stack, reducing coverage.

## Test/Build Signals
Passing means no Helgrind crash or invalid stack unwind while the detached thread exits.
