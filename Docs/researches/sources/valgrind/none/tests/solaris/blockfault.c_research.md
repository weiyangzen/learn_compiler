# Research: sources/valgrind/none/tests/solaris/blockfault.c

## Purpose
Tests behavior when a fault signal such as SIGSEGV is blocked: the process should still take default fault behavior rather than running the installed handler.

## Important APIs/Data Structures
Defines `handler()` that would print `siginfo_t` fields and exit. `main()` obtains an unmapped page, installs a SA_SIGINFO SIGSEGV handler, blocks all signals, and writes to the unmapped page.

## Control Flow
After setup, the final volatile store triggers SIGSEGV while blocked. The source comment states this is equivalent to default handling.

## Dependencies
Depends on stdio, stdlib, signal, and local `tests/sys_mman.h` for `get_unmapped_page()`.

## Integration Points
Solaris none test for blocked synchronous fault handling under Valgrind.

## Risks
The expected behavior is abnormal termination rather than graceful handler exit, so harness expectations must account for signal death. It depends on `get_unmapped_page()` returning an actually invalid address.

## Test/Build Signals
Passing signal is the expected fault diagnostic/termination in the harness. If `handler()` output appears, signal-block semantics are wrong for this test.
