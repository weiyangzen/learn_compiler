# Research: sources/valgrind/none/tests/nocwd.c

## Purpose

`nocwd.c` tests executing a program after the current working directory has become difficult or impossible to resolve. It stresses Valgrind process startup and exec handling when `getcwd`-style assumptions may fail.

## Important APIs and Data Structures

- A stack template string `/tmp/wd_test_XXXXXX` is passed to `mkdtemp`.
- Filesystem APIs used are `chdir`, `mkdir`, `chmod`, and `rmdir`.
- `execlp("echo", "echo", "Hello", "World", NULL)` performs the final exec.
- Error reporting uses `perror`, `printf` headers, and process termination through `exit` or return.

## Control Flow

`main` creates a temporary directory, changes into it, then repeatedly creates and enters `subdir` until a `PATH_MAX`-sized depth budget is exhausted. It removes permissions from the top temporary directory, attempts to remove the current directory's parent component, and then execs `echo Hello World`.

## Dependencies

The test depends on POSIX filesystem and process APIs, a writable `/tmp`, `PATH_MAX`, and an `echo` executable discoverable through `PATH`. Some operations intentionally skip error checking because filesystem behavior varies by OS.

## Integration Points

This is a generic Valgrind `none/tests` exec-path test. It interacts with Valgrind's handling of client current-working-directory state, path lookup, and child image startup after `exec`.

## Risks

The test mutates permissions on a temporary directory and does not clean it up after a successful exec. Platform filesystem limits, permission semantics, or `rmdir` behavior can change how degraded the cwd actually is. Running as a privileged user may bypass permission restrictions and reduce coverage.

## Test and Build Signals

Build success requires standard POSIX headers and libc functions. Runtime success is the exec of `echo`, normally producing `Hello World` and exit status zero. A failure before exec prints one of the explicit `perror` messages; a failure after cwd degradation may expose Valgrind assumptions about resolving the current directory.
