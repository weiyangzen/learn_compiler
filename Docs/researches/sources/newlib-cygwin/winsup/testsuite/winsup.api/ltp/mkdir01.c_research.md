# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/mkdir01.c

## Purpose
This negative test verifies that `mkdir(2)` fails with `EFAULT` when the path pointer is outside the process address space.

## Important APIs/Data Structures
The test uses `mkdir`, `get_high_address`, `TEST`, `TEST_EXP_ENOS`, and LTP result macros. `exp_enos` lists `EFAULT`. The two active inputs are `(char *)-1` and `get_high_address()`.

## Control Flow
Setup installs signal handling and creates a temporary directory. Each loop runs two test cases: one with a path pointer below allocated space and one with a path pointer above allocated space. For each, it calls `TEST(mkdir(pointer, 0777))`, logs errno on failure, and functional mode passes only for `TEST_RETURN == -1` with `TEST_ERRNO == EFAULT`.

## Dependencies
Dependencies include the LTP helper `get_high_address`, Cygwin's invalid user-pointer detection, and standard mkdir errno behavior.

## Integration Points
This checks Cygwin's syscall boundary validation for pathname arguments before filesystem operations proceed.

## Risks
Invalid pointer behavior can vary across platforms or compiler/runtime hardening. If an environment maps an unusual high address, the second case may not behave as intended.

## Test/Build Signals
Expected output has two pass messages for below-space and above-space invalid pointers. Build requires `get_high_address` from the test support library.
