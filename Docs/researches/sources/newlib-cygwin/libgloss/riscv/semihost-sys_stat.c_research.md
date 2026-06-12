# Research: sources/newlib-cygwin/libgloss/riscv/semihost-sys_stat.c

## Purpose
Provides the RISC-V semihosting implementation for `stat`, replacing the normal `ecall` syscall path when semihost specs are used.

## Important APIs/Data Structures
Important functions include `_stat`. This file opens a path, delegates common stat handling, and closes it. It uses semihost data blocks passed to `syscall_errno`.

## Control Flow
The wrapper validates or translates newlib arguments, builds the semihost data block expected by the host, invokes the semihost operation, translates the result into POSIX/newlib return values, and updates descriptor-table state where needed.

## Dependencies
Depends on `semihost_syscall.h`, `machine/syscall.h`, semihost operation ids, and for descriptor operations `semihost_fdtable.h`.

## Integration Points
Built into RISC-V `libsemihost.a`, where it overrides the normal `sys_stat.c` behavior for semihosted programs.

## Risks
Semihost return conventions often report residual counts rather than completed counts, so translation mistakes break I/O semantics. Descriptor-table exhaustion or stale mappings can affect all open files.

## Test/Build Signals
Semihost tests for `stat` plus link checks under `semihost.specs` are the key signals.
