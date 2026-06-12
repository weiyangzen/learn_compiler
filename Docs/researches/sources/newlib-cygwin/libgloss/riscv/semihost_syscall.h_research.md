# Research: sources/newlib-cygwin/libgloss/riscv/semihost_syscall.h

## Purpose
Implements inline RISC-V semihosting trap support and errno translation.

## Important APIs/Data Structures
Defines `__semihost_syscall`, `__syscall_error`, and `syscall_errno`. It places the operation id in `a0`, the data-block pointer in `a1`, and emits the semihost `ebreak` sequence.

## Control Flow
Callers build a data block, invoke `syscall_errno`, execute the semihost trap, and on negative/error-like results query `SEMIHOST_errno` to set newlib `errno`.

## Dependencies
Depends on RISC-V semihosting trap encoding, `machine/syscall.h`, and global `errno`.

## Integration Points
Included by all RISC-V `semihost-sys_*.c` wrappers in `libsemihost.a`.

## Risks
Semihost trap instruction sequences are debugger-sensitive; an unsupported environment will trap or hang.

## Test/Build Signals
Any successful semihost file or exit operation validates this low-level path.
