# Research: sources/valgrind/none/tests/solaris/procfs-cmdline-exe.c

## Purpose
Exercises `/proc/self/cmdline`, `/proc/<pid>/cmdline`, and executable symlink paths so Valgrind can be checked against Linux-style and Solaris-style procfs behavior.

## Important APIs/Data Structures
`open`, byte-wise `read`, `readlink`, optional `readlinkat`, `getcwd`, `snprintf`, `getpid`, `isprint`, and `HAVE_READLINKAT` are key interfaces.

## Control Flow
`main` builds current-directory and pid-specific paths, dumps cmdline bytes with explicit escaping for NULs and nonprintables, then reads executable symlinks through both direct and at-file APIs.

## Dependencies
Depends on `../../../config.h` for feature detection and on procfs path availability for the running OS.

## Integration Points
This is a cross-OS integration probe for Valgrind procfs interception, ensuring Linux-specific handling does not corrupt non-Linux behavior.

## Risks
Output can vary with argv, working directory, and availability of `readlinkat`. The fixed 512-byte buffers assume short paths.

## Test/Build Signals
Expected signals are escaped cmdline records and normalized executable-link results on stderr.
