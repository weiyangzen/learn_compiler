# Research: sources/newlib-cygwin/libgloss/riscv/semihost-sys_read.c

## Purpose
Provides the RISC-V semihosting implementation for `read`, replacing the normal `ecall` syscall path when semihost specs are used.

## Important APIs/Data Structures
Important functions include none visible. This file converts semihost unread-byte results into POSIX bytes-read results. It uses semihost data blocks passed to `syscall_errno`.

## Control Flow
The wrapper validates or translates newlib arguments, builds the semihost data block expected by the host, invokes the semihost operation, translates the result into POSIX/newlib return values, and updates descriptor-table state where needed.

## Dependencies
Depends on `semihost_syscall.h`, `machine/syscall.h`, semihost operation ids, and for descriptor operations `semihost_fdtable.h`.

## Integration Points
Built into RISC-V `libsemihost.a`, where it overrides the normal `sys_read.c` behavior for semihosted programs.

## Risks
Semihost return conventions often report residual counts rather than completed counts, so translation mistakes break I/O semantics. Descriptor-table exhaustion or stale mappings can affect all open files.

## Test/Build Signals
Semihost tests for `read` plus link checks under `semihost.specs` are the key signals.
