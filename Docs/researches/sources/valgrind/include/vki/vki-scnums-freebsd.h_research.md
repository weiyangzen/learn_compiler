# Research: sources/valgrind/include/vki/vki-scnums-freebsd.h

## Purpose

`vki-scnums-freebsd.h` maps FreeBSD system call numbers into Valgrind's Linux-style `__NR_*` naming convention. It lets generic syscall wrapper code use stable `__NR_name` identifiers while targeting FreeBSD's syscall table.

## Important APIs/Data Structures

- The exported surface is a large set of `#define __NR_*` constants, including core process, file, VM, socket, signal, jail, capability, and modern filesystem-related syscalls.
- Compatibility names such as `__NR_freebsd11_mknod`, `__NR_freebsd10_pipe`, and conditionally selected `__NR_freebsd14_getgroups`/`__NR_getgroups` preserve ABI-specific historical syscall slots.
- Comments mark obsolete, removed, or intentionally unsupported syscall numbers so callers can distinguish gaps from omissions.

## Control Flow

This header has no runtime control flow. On inclusion, it imports `config.h` and `<sys/syscall.h>`, then defines syscall constants in numeric table order. A few preprocessor branches choose newer compatibility names when host headers expose `SYS_freebsd14_getgroups` or `SYS_freebsd14_setgroups`; otherwise the generic `__NR_getgroups` and `__NR_setgroups` names are used.

## Dependencies

The file depends on FreeBSD system headers for feature-test macros and on Valgrind `config.h` for the build environment. The numeric values are copied from FreeBSD's syscall table conventions and must remain compatible with the FreeBSD versions Valgrind supports.

## Integration Points

FreeBSD platform syscall wrappers and dispatcher tables use these `__NR_*` constants to select handlers. The Linux-style names are an integration layer between generic Valgrind syscall machinery and FreeBSD's native `SYS_*` names. Compatibility syscall names integrate with wrapper code that needs to distinguish old ABI layouts from current FreeBSD interfaces.

## Risks

FreeBSD syscall tables evolve, and this file contains version-specific compatibility decisions. Incorrect numbering can send a guest syscall to the wrong wrapper, which is especially dangerous for path, descriptor, and memory-management syscalls. Removed or obsolete syscalls can still matter for old binaries; uncommenting or deleting them without wrapper support can break compatibility.

## Test/Build Signals

Build signals include successful FreeBSD target compilation against supported FreeBSD header versions, especially around conditional `SYS_freebsd14_*` names. Runtime signals include correct interception of basic syscalls (`read`, `write`, `mmap`, `openat`, `fstatat`, `close_range`) and no unknown-syscall regressions when running FreeBSD ABI tests or simple dynamically linked programs under Valgrind.
