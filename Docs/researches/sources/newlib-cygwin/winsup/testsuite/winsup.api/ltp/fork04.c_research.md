# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/fork04.c

## Purpose

`fork04.c` checks that environment variables are preserved across `fork()`. The child records selected environment values, and the parent compares them with its own environment after waiting.

## Important APIs/Data Structures

- `TCID="fork04"` and `TST_TOTAL=NUMBER_OF_ENVIRON`.
- Environment-name tables define the variables under comparison.
- Helper functions include `child_environment()` and `parent_environment()` for file-based transfer and comparison.
- `KIDEXIT` identifies the expected child exit code.
- APIs include `fork`, `getenv`, `wait`, `open`, `read`, `write`, `close`, and LTP `TEST`.

## Control Flow

Setup installs signal handling and creates a temporary directory. In each loop iteration, `TEST(fork())` creates a child. The child writes its environment snapshot to a temporary file and exits. The parent waits, validates the child status, then reads the child's data and compares each selected variable with its own `getenv()` result. Matching variables produce pass results; missing or changed values produce broken or failed results.

## Dependencies

The test depends on process address-space cloning, environment inheritance, temporary file I/O, wait status semantics, and LTP harness utilities.

## Integration Points

It integrates fork behavior with C library environment handling in the Cygwin runtime. The file-based handoff intentionally tests that the child can communicate inherited state back to the parent.

## Risks

The result can be affected by the external test environment if expected variables are missing or modified by the runner. File formatting and fixed buffer sizes make robust parsing important. Environment variables containing unexpected delimiters or long values may stress assumptions.

## Test/Build Signals

Pass signals indicate per-variable equality between parent and child values after fork. `TBROK` indicates setup, wait, or missing expected environment state; `TFAIL` indicates changed inherited values. Build requires fork, wait, file I/O, environment APIs, and LTP macros.
