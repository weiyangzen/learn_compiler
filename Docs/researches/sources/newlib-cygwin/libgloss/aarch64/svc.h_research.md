# Research: sources/newlib-cygwin/libgloss/aarch64/svc.h

## Purpose

`svc.h` defines the AArch64 Angel semihosting ABI constants and inline trap helper used by rdimon startup, exit, kill, and syscall code.

## Important APIs and Data Structures

Important data and APIs include `AngelSVC` as `0xF000`, `AngelSVCInsn`/`AngelSVCAsm` using `hlt`, reason-code constants, ADP stopped codes, semihosting feature magic and bit numbers, `param_block_t`, `do_AngelSVC()`, and feature helper prototypes.

## Control Flow

C users include this header to form parameter blocks and call `do_AngelSVC(reason, block)`. Assembly users use `AngelSVCAsm AngelSVC`. The inline helper moves the reason into `w0`, the block pointer into `x1`, executes `hlt`, and returns `x0`.

## Dependencies

It depends on `_ansi.h`, AArch64 inline assembly, and build definitions such as `ARM_RDI_MONITOR`, `SEMIHOST_V2`, and `__ASSEMBLER__`.

## Integration Points

This header is the ABI contract shared by AArch64 `crt0.S`, `_exit.c`, `_kill.c`, `syscalls.c`, and CPU-init exception reporting.

## Risks

The clobber list and `param_block_t` size must remain consistent with the semihosting ABI. Misusing the helper outside monitor-enabled builds can leave call sites without a definition.

## Test and Build Signals

Build signals include successful C and assembly preprocessing. Runtime signals include correct monitor handling of open, read, write, clock, heap-info, command-line, and report-exception calls.
