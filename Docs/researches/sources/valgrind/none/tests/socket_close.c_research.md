# Research: sources/valgrind/none/tests/socket_close.c

## Purpose
Tests closing a UNIX-domain socket twice, including Valgrind fd-leak accounting and close syscall behavior.

## Important APIs/Data Structures
Global `SPATH` names `/tmp/vgtest-foofrob`; global `socket_fd` stores the descriptor. `open_socket()` unlinks the path, creates an AF_UNIX stream socket, prints the descriptor, fills `sockaddr_un`, and binds it.

## Control Flow
`main()` opens/binds the socket, closes it once if valid, then attempts to close the same descriptor again and exits 0.

## Dependencies
Depends on unistd, stdio, sys/socket, stdlib, string, sys/un, and local `fdleak.h` as included by the file. It uses filesystem namespace `/tmp`.

## Integration Points
Generic file-descriptor regression for close handling and leak reporting in the none tests.

## Risks
The fixed socket path can collide if tests run concurrently or leave stale filesystem entries, though `unlink` mitigates startup. Double close intentionally produces an error path at the syscall level.

## Test/Build Signals
Passing output includes descriptor logging and no unexpected abort. Harness may check stderr for fd-leak/close diagnostics.
