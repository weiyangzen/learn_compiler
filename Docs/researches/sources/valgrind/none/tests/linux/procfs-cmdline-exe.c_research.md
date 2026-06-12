# Research: sources/valgrind/none/tests/linux/procfs-cmdline-exe.c

## Purpose
This test reads `/proc/self/cmdline` and `/proc/self/exe`, plus pid-qualified equivalents, to verify Valgrind intercepts procfs pseudo-file access correctly and preserves normal behavior elsewhere.

## Important APIs/data structures
Helpers `test_cmdline()`, `test_readlink()`, and `test_readlinkat()` use `open()`, `read()`, `close()`, `readlink()`, and conditionally `readlinkat()`. Character output is escaped using `isprint()` and explicit handling for backslash and NUL bytes. The file includes `../../../config.h` for `HAVE_READLINKAT`.

## Control flow
`main()` obtains the current working directory, appends a slash, constructs `/proc/<pid>/cmdline`, and reads both self and pid cmdline paths. It then constructs `/proc/<pid>/exe` and reports `readlink()` and `readlinkat()` results for self and pid forms, trimming the cwd prefix from displayed paths when present.

## Dependencies
The test depends on Linux procfs and build-time configuration for `HAVE_READLINKAT`. It also needs a sufficiently sized cwd and path buffer for the test executable path.

## Integration points
This file targets Valgrind's procfs special-case handling for command-line and executable symlink pseudo-files. It is sensitive to how Valgrind rewrites or exposes the client command line and executable path.

## Risks
Output contains command-line bytes and executable paths, so expected files usually need filtering. Long paths may be truncated by the fixed 512-byte buffers.

## Test/build signals
Build requires the generated/local `config.h` and standard POSIX file APIs. Runtime success is structured stderr output for cmdline and readlink/readlinkat results without open/readlink errors.
