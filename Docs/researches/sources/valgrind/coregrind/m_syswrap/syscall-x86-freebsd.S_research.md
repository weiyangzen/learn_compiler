# Research: sources/valgrind/coregrind/m_syswrap/syscall-x86-freebsd.S

## Purpose
This file provides the 32-bit x86 FreeBSD client syscall execution helper for Valgrind. It translates guest stack-based syscall arguments onto the host stack, manages signal masks around the kernel trap, and exposes interruption checkpoints for syscall restart/fixup logic.

## Important APIs/Data Structures
The exported function is `ML_(do_syscall_for_client_WRK)`, with arguments for syscall number, guest state, syscall mask, post mask, ignored signal-set byte size, and a `UChar* cflag` output. It uses VEX x86 offsets for simulated `ESP`, `EAX`, and `EDX`, and writes the carry flag to `cflag`. It exports `ML_(blksys_setup)`, `ML_(blksys_restart)`, `ML_(blksys_complete)`, `ML_(blksys_committed)`, and `ML_(blksys_finished)`.

## Control Flow
The helper sets up an `ebp` frame and reserves alignment padding. At label `1`, it calls FreeBSD `sigprocmask(SIG_SETMASK, sysmask, postmask)` with a fake return address because the syscall ABI expects stack arguments. It then copies eight guest arguments and the guest return address from simulated `ESP` to the real stack. At label `2`, it performs the client syscall with `int 0x80`. Label `3` saves `eax`, `edx`, and the carry flag into Valgrind-managed guest state. Label `4` restores the post-syscall signal mask using another `sigprocmask`. Label `5` returns success; label `7` returns `0x8000 | error` for sigmask failures.

## Dependencies
The file depends on `pub_core_basics_asm.h`, `pub_core_vkiscnums_asm.h`, and `libvex_guest_offsets.h`. It is compiled only for `VGP_x86_freebsd`, uses `__NR_sigprocmask`, and assumes `VKI_SIG_SETMASK == 3`.

## Integration Points
This is the assembly side of the x86 FreeBSD syscall wrapper path. PRE wrappers in C decide which syscalls may run and annotate memory. The assembly helper then performs the actual trap and commits architectural result state. The `blksys_*` exports are consumed by `VG_(fixup_guest_state_after_syscall_interrupted)`.

## Risks
The code assumes at most eight stack arguments, which matches the local syscall helper model but must be revisited for ABI changes. Carry flag capture is part of result semantics, so instructions between `int 0x80` and `setc` must not disturb flags. The comment notes `int 0x80` "should be sysenter?", indicating the implementation prioritizes compatibility over a faster entry path.

## Test/Build Signals
Build signals include successful assembly for `VGP_x86_freebsd` and correct symbol exports. Runtime signals should include syscalls returning both carry clear and carry set, interrupted blocking syscalls, signal-mask restoration checks, and multiword return cases that use `edx`.
