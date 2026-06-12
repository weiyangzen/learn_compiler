# Research: sources/newlib-cygwin/winsup/testsuite/libltp/include/file_lock.h

## Purpose
Declares file and record locking helper APIs for LTP tests.

## Important APIs/data structures
Exports `Fl_syscall_str[128]`, `file_lock(int, int, char **)`, and `record_lock(int, int, int, int, char **)`.

## Control flow
Callers request whole-file or record-range locks and receive status plus optional error text.

## Dependencies
Implementation is in another `libltp` source; it depends on POSIX file locking syscalls and errno reporting.

## Integration points
Supports fcntl and locking tests in the Cygwin testsuite.

## Risks
The exported syscall string is shared mutable state, so in-process concurrent use can race.

## Test/build signals
Build signal is consumers compiling and linking against `libltp.a`; runtime signal is LTP fcntl lock tests.
