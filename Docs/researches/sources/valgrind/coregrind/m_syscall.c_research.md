# Research: sources/valgrind/coregrind/m_syscall.c

## Purpose
This file is Valgrind coregrind's low-level host syscall executor. It converts Valgrind's platform-neutral `VG_(do_syscall)` call into the host ABI's syscall instruction sequence, then normalizes the host result into `SysRes`. It also provides platform-specific `SysRes` constructors and a compact `VG_(strerror)` table for common `VKI_*` errors.

## Important APIs/Data Structures
`VG_(do_syscall)(sysno, a1..a8)` is the public dispatcher in this file. It selects a platform-specific `do_syscall_WRK` helper, arranges arguments according to the host kernel ABI, and returns a `SysRes`.

`VG_(mk_SysRes_*_*)` helpers encode platform error conventions: Linux uses negative `-1..-4095` returns on many architectures, MIPS uses `a3`, PPC `sc` uses `cr0.so`, FreeBSD/Solaris/Darwin use carry/error side channels or class-specific result modes.

For PPC64, the local `argblock` carries syscall number, six arguments, and an extra PPC64LE `sc`/`scv` selector. FreeBSD and Solaris helpers also preserve second return words.

## Control Flow
Preprocessor branches define one `do_syscall_WRK` implementation per target. Most are inline assembly that translates C calling convention to kernel calling convention and executes `syscall`, `int`, `svc`, `sc`, `ecall`, or MIPS `syscall`.

`VG_(do_syscall)` then mirrors those branches. It calls the selected helper, captures any side-channel error flag or second return value, and calls the matching `mk_SysRes` constructor.

Special cases include s390x `mmap` using an argument buffer, Darwin dispatching by syscall class (`UNIX`, `MACH`, `MDEP`), Solaris manually retrying classic syscalls on `EINTR`/`ERESTART`, and PPC64LE honoring the extra `sc`/`scv` flag.

## Dependencies
The file depends on `pub_core_basics.h`, `pub_core_libcassert.h`, `pub_core_vki.h`, `pub_core_vkiscnums.h`, and `pub_core_syscall.h`. It also depends on target macros such as `VGP_amd64_linux`, `VGO_freebsd`, and syscall constants like `__NR_mmap`.

## Integration Points
The normalized `SysRes` output feeds syscall wrappers and result-writing code elsewhere in coregrind. `VG_(strerror)` is used by diagnostics that need stable Valgrind-owned error strings. The assembly helpers here are separate from the `m_syswrap/syscall-*.S` client-syscall trampolines: this file performs syscalls on Valgrind's behalf, while those trampolines execute client syscalls with client signal-mask semantics.

## Risks
The main risk is ABI drift: a wrong register move, error flag interpretation, or stack argument offset silently corrupts syscall arguments or results. PPC64LE `SC_FLAG`/`SCV_FLAG` must remain consistent with other files. Darwin/Solaris/FreeBSD second-result handling must match `SysRes` accessors. Inline assembly lacks broad compile-time type checking, so target-specific build coverage is essential.

## Test/Build Signals
Useful signals are successful per-target compilation and syscall-heavy regression tests on each supported OS/architecture. Runtime tests should cover success, kernel error, large non-error negative Linux returns, dual-result syscalls on BSD/Solaris/Darwin, MIPS/PPC error flag paths, and Solaris restart behavior.
