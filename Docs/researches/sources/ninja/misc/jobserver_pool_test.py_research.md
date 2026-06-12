# Research: sources/ninja/misc/jobserver_pool_test.py

## Purpose

`jobserver_pool_test.py` contains regression tests for `misc/jobserver_pool.py`. It verifies that the wrapper sets or omits `MAKEFLAGS` as expected for default, explicit, disabled, FIFO, and Windows semaphore-name configurations.

## Important APIs and Data Structures

- `_JOBSERVER_CMD` runs `jobserver_pool.py` with the current Python interpreter.
- `_simple_scanf()` converts a restricted scanf-like pattern into regex matching for `%d`, `%s`, and `%%`.
- `JobserverPool` is a `unittest.TestCase` with helper methods for executing commands and checking `MAKEFLAGS`.
- Platform skips guard FIFO tests on Windows and semaphore-name tests on POSIX.

## Control Flow

Each test runs `jobserver_pool.py` around a shell command that echoes `MAKEFLAGS`. The helper captures stdout/stderr, checks return status, parses or compares the value, and asserts that job counts and transport names match expectations.

## Dependencies

It depends on Python `unittest`, `subprocess`, `tempfile`, `re`, shell availability, and the target `jobserver_pool.py`. On Windows, it expects `cmd.exe`; on POSIX, it expects `sh`.

## Integration Points

These tests validate the command-line and environment contract of `jobserver_pool.py`, which supports Ninja's jobserver-related workflows.

## Risks

The tests focus on `MAKEFLAGS` formatting, not token leak detection or actual client consumption of tokens. The local `_simple_scanf()` intentionally supports only narrow patterns. Imported modules such as `platform` and `tempfile` are not central to current tests, suggesting room for cleanup or future expansion.

## Test and Build Signals

Signals include passing `python3 misc/jobserver_pool_test.py` on POSIX and Windows, correct platform skips, valid default CPU-count propagation, and exact FIFO/semaphore naming behavior.
