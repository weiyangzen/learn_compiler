# Research: sources/musl/src/linux/cache.c

## Purpose

Implements the Linux-specific libc entry point `_flush_cache` by translating the public API to raw Linux syscall calls and musl return-value handling.

## Important APIs/Data Structures

Functions and aliases: `_flush_cache`, `__cachectl`, `flush_icache_init`, `__riscv_flush_icache`, `weak_alias(_flush_cache -> cacheflush)`, `weak_alias(__cachectl -> cachectl)`, `weak_alias(__riscv_flush_icache -> riscv_flush_icache)`.

Macros/constants: `VDSO_FLUSH_ICACHE_SYM`, `VDSO_FLUSH_ICACHE_VER`.

Kernel/syscall identifiers: `SYS_cacheflush`, `SYS_cachectl`, `SYS_riscv_flush_icache`.

## Control Flow

`_flush_cache` performs argument conversion and uses raw syscall dispatch for `SYS_cacheflush`, `SYS_cachectl`, `SYS_riscv_flush_icache`. It includes explicit fallback/translation branches. Raw negative errors are returned through `syscall`/`__syscall_ret` unless the source performs additional post-processing.

## Dependencies

Direct includes: `<errno.h>`, `"syscall.h"`, `"atomic.h"`.

Kernel boundary: `SYS_cacheflush`, `SYS_cachectl`, `SYS_riscv_flush_icache`.

## Integration Points

Integrated as a Linux extension or POSIX-adjacent libc symbol. It depends on `src/internal/syscall.h` for architecture-specific syscall dispatch and on public headers for ABI-visible types.

## Risks

ABI drift risk: syscall numbers, argument order, structure layout, and time64 compatibility must match the target architecture exactly.

## Test/Build Signals

Build signal: compile with the target architecture syscall headers so the referenced `SYS_*` and structure layouts are available. Runtime signal: syscall wrapper tests should cover success, kernel `ENOSYS`/`EINVAL` style failures, errno mapping, and any fallback branch present in the source.
