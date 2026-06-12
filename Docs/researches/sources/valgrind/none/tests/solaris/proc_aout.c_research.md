# Research: sources/valgrind/none/tests/solaris/proc_aout.c

## Purpose
Verifies Solaris simulation of `/proc/self/path/a.out` and `/proc/<pid>/path/a.out` for both `readlink` and `readlinkat`.

## Important APIs/Data Structures
`getcwd`, `snprintf`, `getpid`, `readlink`, `readlinkat`, `AT_FDCWD`, and `PATH_MAX` are the key interfaces.

## Control Flow
`main` records the current directory, builds the pid-specific proc path, and calls helper functions that print the target after stripping the current directory prefix.

## Dependencies
Depends on Solaris procfs path entries and at-file APIs from `<sys/fcntl.h>`.

## Integration Points
Integrates with Valgrind procfs path virtualization, especially executable-path reporting for self and pid aliases.

## Risks
Output depends on current working directory and executable link resolution; the prefix-stripping logic assumes relative test execution from the build tree.

## Test/Build Signals
Success is stable printed `readlink` and `readlinkat` results for both self and explicit pid paths.
