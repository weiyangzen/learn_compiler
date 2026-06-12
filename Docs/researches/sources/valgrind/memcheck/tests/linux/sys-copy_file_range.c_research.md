# Research: sources/valgrind/memcheck/tests/linux/sys-copy_file_range.c

## Purpose
Exercises Memcheck checking for Linux `copy_file_range` arguments, covering valid file-to-file copy and invalid pointer/file descriptor cases.

## Important APIs/data structures
Uses `open`, `write`, `lseek`, `fstat`, `copy_file_range`, `close`, `unlink`, `struct stat`, `loff_t`, and `VALGRIND_MAKE_MEM_UNDEFINED`.

## Control flow
Creates a source file, writes fixed content, opens a destination file, copies the full length with valid arguments, then performs three invalid calls using an undefined offset pointer, an invalid output offset pointer, and bad file descriptors.

## Dependencies
Requires GNU libc exposure of `copy_file_range` via `_GNU_SOURCE` and Linux kernel support for the syscall.

## Integration points
Targets Valgrind's syscall wrapper for `copy_file_range`, particularly pointer validity and initializedness of optional offset arguments.

## Risks
Old kernels or filesystems may not support `copy_file_range` uniformly. The test uses fixed temporary filenames in the working directory.

## Test/build signals
A successful native path creates and removes `copy_file_range_source` and `copy_file_range_dest`; Memcheck should report the deliberate bad argument uses.
