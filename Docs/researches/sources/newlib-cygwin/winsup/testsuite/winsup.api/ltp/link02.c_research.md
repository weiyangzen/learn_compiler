# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/link02.c

## Purpose
This file tests the basic success path for `link(2)` by creating a hard link to a regular file and comparing link counts.

## Important APIs/Data Structures
The test uses `open`, `close`, `link`, `stat`, `unlink`, `strcpy`, and LTP harness functions. Important globals are `Fname`, `Lname`, `TCID="link02"`, `TST_TOTAL=1`, and `exp_enos`.

## Control Flow
`setup` installs signal handling, creates and enters a temporary directory, creates `tfile`, and prepares the link name `lfile`. In each loop iteration, `TEST(link(Fname, Lname))` is executed. On success, functional mode stats both paths and requires both `st_nlink` values to be greater than one and equal. The link is removed before the next iteration.

## Dependencies
The file depends on POSIX hard-link and stat semantics and on the test filesystem supporting hard links. It also depends on the LTP temporary-directory helpers.

## Integration Points
This validates Cygwin's filesystem link implementation and metadata reporting through `stat`. It also checks that temporary test cleanup works through `tst_rmdir`.

## Risks
The test does not compare device or inode values, only link counts. Filesystems without hard-link support or with unusual metadata behavior can fail independently of the syscall wrapper.

## Test/Build Signals
Expected pass reports matching link counts after `link(tfile, lfile)`. Build requires stat, fcntl, errno, signal, and LTP harness support.
