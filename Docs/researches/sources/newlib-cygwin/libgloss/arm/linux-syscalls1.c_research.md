# Research: sources/newlib-cygwin/libgloss/arm/linux-syscalls1.c

## Purpose
This file provides C helpers that complement the ARM Linux syscall assembly layer: heap break management, errno conversion, wait convenience wrappers, and reboot argument marshalling.

## Important APIs/Data Structures
It maintains static `curbrk`, initialized to linker symbol `_end`. Public functions include `brk`, `_sbrk`, alias `sbrk`, `_set_errno`, `_wait`, `waitpid`, and `reboot`. It declares external syscall wrappers `_brk`, `wait4`, and `_reboot`.

## Control Flow
`brk` calls `_brk(addr)`, updates `curbrk`, and reports `ENOMEM` if the returned break is below the requested address. `_sbrk` returns the old break after extending by an increment. `_set_errno` converts negative syscall returns to `errno` and `-1`; non-negative values pass through. `_wait` and `waitpid` call `wait4`, and `reboot` supplies Linux magic constants to `_reboot`.

## Dependencies
It includes `<errno.h>`, `<stdint.h>`, and `<sys/wait.h>`. It depends on `_end` from the linker and syscall wrappers generated in `linux-syscalls0.S`.

## Integration Points
`_set_errno` is the shared tail for assembly wrappers. `_sbrk` is the newlib heap growth hook. The wait and reboot wrappers expose libc-compatible interfaces over raw syscalls.

## Risks
Pointer comparison in `brk` assumes linear address ordering and a kernel-compatible break interface. `curbrk` is process-global and not thread-safe. Heap growth has no explicit collision check with stack or mappings.

## Test/Build Signals
Link tests should ensure `_end`, `_brk`, `_set_errno`, and `sbrk` resolve. Runtime checks should cover negative syscall errno mapping, monotonic `sbrk`, and `waitpid` delegation to `wait4`.
