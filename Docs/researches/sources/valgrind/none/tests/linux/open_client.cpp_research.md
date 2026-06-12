# Research: sources/valgrind/none/tests/linux/open_client.cpp

## Purpose
This C++ regression test checks that attempts to open the running executable for writing fail with `ETXTBSY` and do not crash Valgrind. It covers ordinary `open`, raw `SYS_open`, `openat`, and `openat2` paths using direct, procfs, pid-qualified, relative, and directory-relative names.

## Important APIs/data structures
The test uses `std::vector` for flag and path sets, `std::string` for path construction, `open()`, `openat()`, `syscall(SYS_open)`, `syscall(SYS_openat2)`, `struct open_how`, `close()`, and `chdir()`. The flag combinations are `O_WRONLY|O_CREAT|O_TRUNC`, `O_WRONLY`, and `O_RDWR`.

## Control flow
`main()` builds path variants for `argv[0]`, `/proc/self/exe`, and `/proc/<pid>/exe`. For each path and flag combination, it expects open attempts to fail with `ETXTBSY`. It then opens the parent directory and tests `openat()` and `openat2()` against `linux/open_client`, including an `RESOLVE_IN_ROOT` case. Finally it changes to the parent directory and repeats relative path checks.

## Dependencies
The file depends on Linux procfs behavior, executable text-busy semantics, and optionally `openat2` syscall support. C++ exceptions are used as assertions.

## Integration points
The test targets Valgrind syscall wrappers and path translation for self-executable opens, especially historical crash paths involving truncating the client executable through `/proc/self/exe` or equivalent names.

## Risks
The test assumes it is run from a directory layout where `..` contains `linux/open_client`. If the harness runs it elsewhere, directory-relative checks can fail for reasons unrelated to the syscall behavior.

## Test/build signals
Build requires C++ plus Linux open/openat2 headers. Runtime success is no output and zero exit; failures throw exceptions naming unexpected open success or incorrect `errno`.
