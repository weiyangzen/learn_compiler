# Research: sources/newlib-cygwin/winsup/utils/path.h

## Purpose
`path.h` declares the shared path translation, symlink probing, fstab parsing, and test hook interfaces used by Cygwin utility sources and MinGW diagnostic tools.

## Important APIs/Data Structures
- `struct mnt_t` stores native path, POSIX path, and mount flags.
- `cygpath` and `cygpath_rel` allocate converted Win32 paths.
- `is_exe`, `is_symlink`, and `readlink` inspect Win32 file handles.
- `get_word` and `get_dword` read little-endian values from file handles.
- `from_fstab_line` parses one fstab line.
- `mount_table` and `max_mount_entry` expose the current parsed mount table.
- `testsuite_getcwd` and `testsuite_read_mounts` are hooks used when compiling the path test suite.

## Control Flow
The header itself has no control flow. It defines the contracts that `path.cc`, `mount.cc`, MinGW `cygcheck`, MinGW `strace`, and `testsuite.cc` share.

## Dependencies
The declarations use Win32 types such as `HANDLE`, `DWORD`, and `LPSTR`, so consumers must include or otherwise have Windows type definitions available before or through nearby includes. `SYMLINK_MAX` defaults to 4095 if not already defined.

## Integration Points
This header is included by `path.cc`, `mount.cc`, `dump_setup.cc`, `cygcheck.cc`, `strace.cc`, and MinGW tests. It is the central contract between fstab/mount parsing and utilities that need Cygwin-like path behavior.

## Risks
The global `mount_table` interface is mutable and not thread-safe. `cygpath` returns allocated memory, so callers need to manage ownership. The test hooks are always declared, but only meaningful in `TESTSUITE` builds.

## Test/Build Signals
Source-visible build signals are its Win32-typed declarations and inclusion by the listed path consumers. The `testsuite.cc` driver validates the most important externally visible path conversion contract.
