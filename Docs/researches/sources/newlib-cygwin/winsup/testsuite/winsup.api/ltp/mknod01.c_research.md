# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/mknod01.c

## Purpose
This test exercises `mknod(2)` across several node mode values, including regular files, FIFOs, character devices, block devices, and setuid/setgid regular file modes.

## Important APIs/Data Structures
The central data structure is `tcases[]`, an array of mode values such as `S_IFREG|0777`, `S_IFIFO|0777`, `S_IFCHR|0777`, `S_IFBLK|0777`, and setuid/setgid regular modes. The test uses `mknod`, `unlink`, `rmdir`, `geteuid`, and LTP macros. `TST_TOTAL` is computed from `tcases`.

## Control Flow
Setup creates a temporary directory, checks for root on non-Cygwin builds, and builds a path `./tnode_<pid>`. Each loop iterates over `tcases`, calls `TEST(mknod(Path, tcases[i], 0))`, reports pass on success, then removes the created node using `unlink` or `rmdir`.

## Dependencies
Dependencies include `mknod` support for the compiled mode set, permissions sufficient for special nodes, and LTP cleanup helpers. The root requirement is skipped under `__CYGWIN__`.

## Integration Points
This test probes how Cygwin handles POSIX node creation requests, including modes that may map poorly to Windows filesystem semantics.

## Risks
Character and block special node creation may fail on platforms or filesystems that do not support them. The test performs only success/nonfailure verification and does not stat resulting node types.

## Test/Build Signals
Expected pass reports successful `mknod` for each mode in `tcases`. Build requires mode constants and LTP harness headers.
