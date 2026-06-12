# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/symlink01.c

## Purpose
`symlink01.c` is a broad symbolic-link behavior harness, not only a `symlink(2)` test. With `ALL` enabled it can exercise symlink interactions for `symlink`, `readlink`, `stat`, `lstat`, `mkdir`, `rmdir`, `chdir`, `link`, `unlink`, `chmod`, `utime`, `rename`, and `open`.

## Important APIs/Data Structures
The primary data model is `struct all_test_cases`, which stores a test id, expected-failure flag, expected errno, pass-message index, setup callback, validation callback, and three path arguments. `struct tcses` groups slices of `test_objects[]` by logical syscall. Helpers create symbolic links and regular files (`creat_symlink()`, `creat_object()`, `creat_both()`, `creat_path_max()`), validate state (`ck_symlink()`, `ck_object()`, `ck_both()`, `ck_path_max()`), and dispatch syscall-specific checks (`do_EEXIST()`, `do_ENOENT()`, `do_ELOOP()`, `do_readlink()`, `do_open()`, etc.).

## Control Flow
`main()` parses standard LTP options plus `-T`, selects either all cases or one logical test group, then calls `do_syscalltests()`. Each test case deletes common scratch names, runs the setup callback, validates the precondition, and either dispatches to an expected-errno handler or to a success-path handler. Success handlers verify concrete behavior, such as `readlink()` content, `stat()` equivalence through symlink resolution, object preservation after unlinking a symlink, mode changes through symlinks, timestamp changes, rename semantics, and read/write behavior through `open()`.

## Dependencies
The file depends on POSIX filesystem and symlink APIs, `PATH_MAX`, `utime.h`, `sys/param.h`, and the LTP `TEST()`/reporting framework. It also relies on `TESTDIR` from the harness for `chdir()` verification.

## Integration Points
The default test id is `symlink01`, but the `-T` option can select aliases such as `readlink01`, `stat04`, `lstat01`, `mkdir05`, `rmdir03`, `chdir01`, `link01`, `unlink01`, `chmod01`, `utime01`, `rename01`, or `open01`. This lets one source file back multiple LTP-style executable identities or logical cases.

## Risks
The harness is table-driven and offset-sensitive: `all_tcses[]` points into exact positions in `test_objects[]`, so adding/removing cases can silently misgroup tests. Several expected-failure cases are disabled with `test_fail = -1` but remain in the table to preserve offsets. The `EXDEV` rename case is present but disabled, and path-length construction assumes `PATH_MAX` semantics. Some checks use legacy interfaces such as `bcmp()` and format inode values with implementation-sensitive specifiers.

## Test/Build Signals
Passing output is group-specific and comes from `msgs[]`. Useful build signals include availability of symlink-capable filesystem semantics, LTP `TESTDIR`, and POSIX calls for `readlink`, `lstat`, `utime`, and `rename`.
