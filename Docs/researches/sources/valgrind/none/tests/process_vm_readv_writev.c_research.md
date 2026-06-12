# Research: sources/valgrind/none/tests/process_vm_readv_writev.c

## Purpose
This test validates Valgrind handling of Linux `process_vm_readv` and `process_vm_writev` when local and remote iovec arrays have different segmentation. It uses the current process as both source and destination.

## Important APIs/data structures
The core data structures are two-element `struct iovec` arrays for local and remote buffers. `status` records cumulative success or failure. Feature guards `HAVE_PROCESS_VM_READV` and `HAVE_PROCESS_VM_WRITEV` control which tests compile.

## Control flow
`main()` conditionally calls `test_process_vm_readv()` and `test_process_vm_writev()`. The read test copies bytes from selected positions of `rbuf` into selected positions of `lbuf` and expects `1B3CE6`. The write test copies selected `lbuf` bytes into `rbuf` and expects `A24D5F`.

## Dependencies
The file depends on `config.h` feature detection, Linux `<sys/uio.h>` declarations, `getpid`, and C string comparison/diagnostics.

## Integration points
It exercises Valgrind syscall wrappers and memory-access checking for cross-process vector I/O. Because the pid is `getpid()`, failures isolate wrapper/iovec behavior without needing another process.

## Risks
The APIs are Linux-specific and may be absent on older libc/kernel combinations. Partial transfer semantics could complicate expectations if the syscall is emulated incorrectly.

## Test/build signals
The test exits with `EXIT_SUCCESS` if enabled syscalls produce the exact expected strings. `perror` or an expected/got diagnostic indicates syscall wrapper or iovec accounting failure.
