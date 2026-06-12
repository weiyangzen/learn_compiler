# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/fork01.c

## Purpose

`fork01.c` is a two-part basic `fork(2)` test. It verifies that `fork()` succeeds and that the PID returned to the parent matches the PID observed by the child.

## Important APIs/Data Structures

- `TCID="fork01"` and `TST_TOTAL=2`.
- `KIDEXIT=42`, `FILENAME="childpid"`, and `LINE_SZ=20`.
- `child_pid()` writes `getpid()` to `childpid`.
- `parent_pid()` reads the file, converts it with `atoi`, and compares it with `TEST_RETURN`.
- Main APIs include `fork`, `wait`, `creat`, `open`, `read`, `write`, `close`, and LTP `TEST`.

## Control Flow

`main()` parses options, installs setup, and loops. Each iteration calls `TEST(fork())`. On `-1`, it reports failure and breaks. In the child, `child_pid()` records the child PID and exits with `KIDEXIT`. In the parent, the test reports fork success, waits for the child, verifies wait returned the same child PID, checks the exit status, and then calls `parent_pid()` to compare the child's self-reported PID with the parent's fork return.

## Dependencies

The test depends on process creation, wait status macros, temporary-directory support, basic file I/O, and the LTP harness.

## Integration Points

It exercises Cygwin's fork implementation together with wait and filesystem visibility between parent and child. Harness integration supplies loop/repetition and cleanup behavior.

## Risks

The PID transfer uses a fixed filename in the temp directory; repeated concurrent copies require harness isolation. `write()` writes a full 20-byte buffer even though the formatted PID is shorter, so parsing relies on the initial numeric prefix. Exit status checking must account for encoded wait status.

## Test/Build Signals

Passing output requires fork success, successful wait, expected child exit, and matching PID values. Build requires `fork`, `wait`, and LTP macros. Any file I/O failure becomes `TBROK` because it prevents PID comparison.
