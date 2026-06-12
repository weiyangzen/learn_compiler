# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/chdir04.c

## Purpose

This negative `chdir(2)` test verifies errno reporting for an overly long directory name, a nonexistent directory, and an invalid pathname pointer.

## Important APIs/Data Structures

`struct test_case_t` maps each directory argument to an expected errno. Cases are `bad_dir` expecting `ENAMETOOLONG`, `/tmp/noexistdir` expecting `ENOENT`, and `(void *)-1` expecting `EFAULT`. `exp_enos` advertises these errnos to the harness.

## Control Flow

`setup` installs signals, honors pause, and enters a temporary directory. The main loop iterates over the three cases, calls `TEST(chdir(TC[i].dname))`, requires `-1`, logs errno, and compares `TEST_ERRNO` with the table.

## Dependencies

The test depends on the LTP harness, filesystem pathname length limits, `/tmp/noexistdir` not existing, and Cygwin returning `EFAULT` for invalid user pointers.

## Integration Points

It probes winsup's pathname validation and error mapping for `chdir`, including pre-filesystem pointer checks and filesystem lookup failures.

## Risks

The `bad_dir` string is a fixed long component, not dynamically tied to the host's actual maximum filename length. If `/tmp/noexistdir` exists, the `ENOENT` case fails for environmental reasons. Invalid pointer behavior may vary by ABI or signal-safety layer.

## Test/Build Signals

Passing output is three expected failures with exact errno matches. Build requires `strerror` visibility through included headers and LTP harness macros.
