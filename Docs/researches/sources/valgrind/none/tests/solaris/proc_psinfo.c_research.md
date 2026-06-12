# Research: sources/valgrind/none/tests/solaris/proc_psinfo.c

## Purpose
Reads Solaris `/proc/{self,pid}/psinfo` through `open` and `openat` to verify Valgrind intercepts and populates process argument metadata.

## Important APIs/Data Structures
`psinfo_t`, `open`, `openat`, `read`, `close`, `AT_FDCWD`, `pr_fname`, `pr_psargs`, `pr_argc`, and `pr_argv` are the important structures and fields.

## Control Flow
`main` builds a pid path and invokes `test_psinfo` four times: self and pid paths through both `open` and `openat`. Each helper reads one `psinfo_t` and prints name, args, argc, and each argv string.

## Dependencies
Depends on Solaris `<procfs.h>` and Valgrind procfs pseudo-file handling.

## Integration Points
Integrates with command-line/procfs tests by checking both path aliases and at-file syscall variants.

## Risks
`psinfo.pr_argv` is treated as an in-process pointer array after reading the structure; this depends on Valgrind producing pointer values valid in the test process.

## Test/Build Signals
Stable output includes the executable name, psargs, argc, and argv entries for all four access modes.
